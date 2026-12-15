# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.346` → `2.1.347`**（AOT 构建，**109 条改动**）
> 部署前请先看第一节的兼容性要求，以及第二节的**破坏性变更**。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.347-linux-x86_64.tar.gz` | 完整离线包（**155 MB**，解包后 308 MB） |
| `claude-offline-2.1.347-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = b8b972e4dbf4ac14a069d5f2d34c25c7bf19fb98b15211219a479301fb60b83f
```

---

# 第一部分：兼容性与环境要求（部署前必读）

## 一、硬性要求（逐项实测）

| 项 | 要求 | 依据 / 实测 |
|---|---|---|
| 架构 | **x86-64** | ELF `Machine: x86-64` |
| **CPU 指令集** | **SSE4.1 及以上**（Penryn/Nehalem，2008+）；**不需要 AVX/AVX2** | 反汇编采样 |
| **内核** | **≥ 3.2.0** | ELF ABI tag |
| glibc | 最高只需 `GLIBC_2.26`（随身运行时 2.31 足够） | `readelf -V` |
| libstdc++ | 二进制**不依赖** | `readelf -d` |
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError`；540 → 通过（339~347 均复检） |
| 内存 | `--version` ≈ 28 MB；`--help` ≈ 92 MB | `/usr/bin/time -v` |
| **`vm.overcommit_memory`** | **不能是 2** | 官方 changelog；本机为 0，未实测 |
| **seccomp** | 需允许 `personality` 系统调用 | **本版修复**：被 seccomp 拦截时启动崩溃 |

## 二、安全加固环境：比旧版更友好 ✅

`GNU_STACK=RW`（无需可执行栈）、有 `GNU_RELRO`、**AOT 去掉 JIT 故不需要 W^X**、未使用 `io_uring`。

## 三、前后版本兼容（实测全部通过）✅

新版写配置 → 旧版读（降级）✅；旧版写配置 → 新版读（升级）✅；两版本并存共用 runtime ✅。

## 四、⚠️ 服务器部署的风险点

| # | 风险 | 应对 |
|---|---|---|
| 1 | **NFS 家目录会变慢** | 本地盘更快（`--help` 87→32 ms）；网络盘明显变慢（9p 上 `--version` 34→221 ms）。**建议装到本地盘** |
| 2 | **栈限制** | 部署前查 `ulimit -s`，必要时 `ulimit -s 8192` |
| 3 | **`vm.overcommit_memory=2`** | 部署前 `sysctl vm.overcommit_memory`（应 0 或 1） |
| 4 | **无 JIT → 重计算变慢** | 插件大量计算时明显 |
| 5 | **内部 CA 证书（本版起更严）** | 见下「TLS 校验变严」 |

## 五、上线前自检

```bash
ulimit -s                                    # 需 ≥ 540
cat /proc/sys/vm/overcommit_memory            # 应为 0 或 1
uname -r                                      # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1      # 应输出 sse4_1
grep -i seccomp /proc/self/status             # 需允许 personality 调用

./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.347-linux-x64 --version
# 期望: 2.1.347 (Claude Code)
```

---

# 第二部分：更新说明（2.1.346 → 2.1.347，109 条）

## ⛔ 破坏性变更（升级前必看）

| # | 变更 | 影响的场景 |
|---|---|---|
| 1 | **`CLAUDE_CONFIG_DIR` 设置后，`~/.claude` 的指令不再加载**；要保留需在其 `CLAUDE.md` 里加 `@~/.claude/CLAUDE.md` 并把 `rules` 链到 `~/.claude/rules` | 用了自定义配置目录的 |
| 2 | **TLS 校验变严**：拒绝未标记为 CA、或用途受限的可信根/中间证书；需重签发并移除旧证书 | **内网自签/私有 CA 环境要检查** |
| 3 | **Bash 允许规则（如 `Bash(rm *)`、`Bash(sed *)`）不再覆盖被 `xargs` 调用的命令**（会询问，`claude -p` 里直接拒绝） | 无人值守脚本 |
| 4 | **Agent SDK 应用 / GitHub Actions**：带 shell 语法（`$`、方括号等）的只读 Bash 命令，现在需要应用权限或 `Bash` 允许规则 | SDK 集成 |
| 5 | **`$N` 解析改为单个数字**：`$10` 不再指第 10 个参数，改用 `$ARGUMENTS[10]`；`ID$1` 这种写法保持原样 | 技能/命令里的 `$` 参数 |
| 6 | **`rm` 安全检查**：macOS/Linux/WSL 会拒绝 `rm` 家目录、整盘或顶层系统目录（即使写在脚本里）；会改变 Claude 的 `PATH`（Bazel 用户需设 `--action_env=PATH=...`） | 极端删除操作 |
| 7 | **400 错误恢复策略变了**：经网关/Bedrock/Vertex/Foundry 遇到不明 400 时，先重试一次，然后**关闭可选 API 特性**直到 `/clear` | 网关 |
| 8 | **自定义 base URL/网关首次响应等待改为固定 5 分钟**（原 5~6 分钟）；要等更久需提高 `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | 内网慢网关 |

## ⭐⭐ 与你（网关 / 关遥测 / NFS / 压缩）最相关的 8 条

| # | 修复 / 改进 |
|---|---|
| 1 | **修「防火墙、代理或组织策略拦截（403）时，Claude Code 却提示你去 `/login` 或登录」** —— 内网误诊 |
| 2 | **修「经网关时，auto 模式对它自己提的问题忽略你的回答」**（也修了对运行中子代理、终端里拒绝提示/计划时的忽略） |
| 3 | **修「`/effort` 或压缩后，经会丢弃/改写 effort 设置的网关时每一轮都失败」**；以及 **LiteLLM 回退到旧模型时回合失败** |
| 4 | **改进「关遥测 / Bedrock / Vertex / Foundry 下的读取」**：可打开 `@` 提及的短 PDF、读长 PDF 前 10 页、一次最多找 500 个文件 |
| 5 | **改进「关遥测 / 云厂商下的压缩」**：会告知 Claude 哪些技能被截断，便于重新加载 |
| 6 | **修「`/compact` 后、或压缩恰好发生在新提示前时，Claude 被告知"继续上一个任务、不要问你"」** |
| 7 | **修「`SessionStart` 钩子往 `CLAUDE_ENV_FILE` 追加的行在每次恢复/压缩后重复，导致每条 Bash 命令都失败」** |
| 8 | **修「钩子的 `watchPaths` 指向巨大文件夹时打字冻结数秒」**（NFS 相关） |

## 一、其他重要修复

- 修「经公司证书（证书限制 IP 范围）时的连接失败」 —— **内网证书**
- 修「`WebFetch` 允许规则不覆盖 Claude 通过子代理读的页面」（auto 模式会逐个审查，`ask` 规则会让它询问或在 `claude -p` 里失败）
- 修「`/mcp` 的 "Re-authenticate" 会把你登出部分服务器」→ 现在先选 Clear authentication
- 修「HTTP 服务器的首次工具列表被截断、或加载中变化时，MCP 工具整会话缺失或过旧」
- 修「`--channels` 的消息在 Claude Code 列出工具前发出会丢失」
- 修「`--continue` 在 worktree 里打开桌面 App 的旧对话副本；`/resume` 重复列出已停止的后台会话或给出旧 `CLAUDE.md`」
- 修「`/rewind` 留下已移除消息启动的 agent」；`--rewind-files` 无文件恢复时退出码 1
- 修「Claude 覆盖未读过的已保存记忆，或覆盖另一会话加进 `MEMORY.md` 的行」
- 修「Jupyter 笔记本单元无 ID 时删错/覆盖错单元」
- 修「子代理在你停止后因迟到的消息重启」；"Send now" 有时把子代理停掉而非移到后台
- 修「子代理无法写名字以 report/summary/findings/analysis 开头的 `.md` 文件」
- 修「子代理与工具无法打开 Claude 工作时你发送的图片」
- 修「技能/命令里的 `$20` 这类价格被参数覆盖」；`$N` 改为单数字
- 修「`enabledPlugins` 里配置但本机未装的插件不加载」；短 `claude -p` 里 claude.ai 插件不加载
- 修「`--plugin-dir`/`--mcp-config`/`--agents` 会话在管理员移除 `disableSideloadFlags` 后仍被拒」
- 修「`/clear` 后 `SessionStart` 钩子消息不显示」「`mcp_tool` 钩子的纯文本到不了 Claude」「插件 `InstructionsLoaded` 钩子在 `claude -p` 启动时不跑」
- 修「键位文件很大时启动冻结」
- 修「启动时按 Enter 发送消息却接受了"试试全屏"的提议，导致重启并丢失消息」
- 修「`/ultrareview` 启动时按 Esc 提示 "cancelled" 但审查仍在跑并计费」→ 现在会真的停止
- 修「`/cost` 与状态栏在 Claude 问过 advisor 后报告并不存在的 prompt cache miss」
- 修「红色 "Auto-update failed" 一直留着到退出」
- 修「计划模式在 `claude -p` 里花多轮找不存在的工具」
- 修「`claude purge` 声称会删实际保留的记忆（如 worktree 的）」→ 现在会警告保留项
- 修「仓库 git 钩子在 Claude Code 创建 worktree 后不再运行」（`core.hooksPath` 以 `~` 开头时）
- 修「tmux/iTerm2 面板里按 `←` 或运行 `/background`、`/tui`、`/setup-bedrock` 会退出团队」
- 修「`@./` 这类路径列表：Windows 上 Tab 关闭列表；Enter/Tab 覆盖别的词或选到相似文件」
- 修「全屏复制文本带上 `@`/`/` 菜单背后的多余行，或缺少 "Jump to bottom" 下的词」
- 修「窄窗口截断 `/memory` 文件名与 `/model` 默认模型」
- 修「磁盘不报告可用 inode 时，失败命令被归咎于 inode 不足」
- **Linux：修「seccomp 拦截 `personality` 系统调用时启动崩溃」**
- macOS：修「2.1.346 回归：设置通配 `Read` 拒绝规则时，网络/云盘沙箱命令启动要几分钟」
- Windows：修「安装 Astrill VPN 时启动崩溃」；映射网络盘项目启动变慢

## 二、新增

| 项 | 说明 |
|---|---|
| **`/eval-builder`**（付费版 beta） | 在过去的 PR 上测试 `/code-review`，看改 `REVIEW.md` 是否有帮助 |
| **auto 模式拦截后允许操作的提示** | 终端里按 `ctrl+x y` 永久允许、`ctrl+x o` 允许一次 |
| **设备管理登录**：`inferenceIdpOidc` + `ANTHROPIC_BASE_URL` | 无 `apiKeyHelper` 脚本，直接用身份提供方登录 |
| **MCP 服务器的技能**（beta，需管理员设 `disableDirectMcpSkills: false`） | Bedrock/Vertex/Foundry 等，`claude -p` 除外 |
| **MCP 任务**（长时工具调用） | fork、VS Code/Desktop 子代理中；`CLAUDE_CODE_DISABLE_MCP_TASKS=1` 关闭 |
| **`/desktop` 与 `claude --desktop`** | API key 或 Console 账户也可用；复制会话前会询问 |
| **Enterprise Admin Console 登录到期前 7 天警告** | 启动时、`-p` 的 stderr、`claude auth status` |
| **OTel HTTP 导出重试** + IPv6 + `user:password@` 端点 | |
| **Artifact 搜索**（按标题找） | |
| **`/logout` 会尝试让 MCP 服务器吊销登录** | 部分服务器会把你其他电脑也登出 |
| **全屏鼠标改进**、**屏幕阅读器改进** | 标题/引用会说明；VoiceOver 读完每条回复 |

## 三、其他行为变更

- **计划模式**会在意图不明确时更常先询问
- `/remote-control <消息>` 现在会开启 Remote Control 并发送消息；要命名会话用 `/rename`；`/remote-control off` 关闭
- 网关提示头：tmux/iTerm2 面板中的队友发送 `x-claude-code-request-class: subagent`（原 `main`）
- OTel `claude_code.llm_request` 的 `gen_ai.request.model` 去掉 `[1m]` 标签；`gen_ai.response.id` 改为消息 ID
- 从连接器与网页保存的文件：仅你自己可读（macOS/Linux）；macOS/Windows 标记为已下载
- `/code-review` 默认只审当前分支（Graphite/git-town 栈）；"Important" 标签去掉
- mods 的例行行（加载/重载）不再进 transcript
- 自托管 runner：多项变更（本包不涉及）
- VSCode：约 22 项修复/改进（"Show older messages" 按钮、`claudeCode.transcriptWidth` 设置、新外观速度提升等）

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.347（原生二进制，**298.5 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `4e4eea99…4fb9` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = 4e4eea994ca6eb684ac161b897e1871aa286d900b57cd7a0a813c96cdc394fb9
            size   = 313,025,280 bytes
```

> **下载方式**：从国内镜像下载，再**按官方 manifest 逐字节校验通过**，并随包附带官方 `manifest.json`（2,101 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.347-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.347-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.347 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 298MB（符号链接，但离线包不能删）
bash install-offline.sh --system-glibc   # 用目标机 glibc（需 ≥2.26）
bash install-offline.sh --force          # 覆盖已安装（会先备份）
bash install-offline.sh --no-path        # 不改 shell rc
```

## 四、配置模型端点

```bash
mkdir -p ~/.claude
cat > ~/.claude/settings.json <<'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://内网网关地址:端口",
    "ANTHROPIC_AUTH_TOKEN": "你的密钥",
    "ANTHROPIC_MODEL": "模型名"
  }
}
EOF
chmod 600 ~/.claude/settings.json      # 内含密钥，收紧权限
```

- 网关需要短期令牌时可用 `customHeadersHelper`（2.1.341 起）。
- 网关拒绝新增的 beta 头时：`"CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"`（**本版新增说明**）。
- 首次响应等待已固定 5 分钟；要等更久提高 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS"`。
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 网关改写 API 错误导致卡住时：加 `"CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE": "1"`。
- **2.1.345 起 `sandbox.autoAllowBashIfSandboxed` 不再自动放行沙箱 Bash**，无人值守需用显式规则。

> **离线安装 ≠ 离线调用模型**。

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.347   # 二进制 298.5 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**305 MB**（含 5.9 MB 运行时）。

## 六、卸载

```bash
rm -rf ~/.local/share/claude ~/.local/bin/claude ~/.claude.json
# 想连模型配置一起清：rm -rf ~/.claude
# 再删掉 ~/.bashrc 里 "# >>> claude-code >>>" ~ "# <<< claude-code <<<" 之间的行
```

## 七、注意事项

1. `claude` 首次交互运行会尝试登录 Anthropic 官方账号；内网请改用 API Key + 自建 `BASE_URL`。
2. 随身运行时只解决 **glibc 版本**问题，不改变架构与内核要求（x86_64、**内核 ≥ 3.2**）。
3. 已自动写入 `DISABLE_AUTOUPDATER=1` 与 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`。
4. **升级**：`bash install-offline.sh --force`（先备份旧目录），`~/.claude/settings.json` 会沿用。
5. **本版是 AOT 构建**：注意**栈 ≥540 KB**、**`vm.overcommit_memory` ≠ 2**、**NFS 家目录会变慢**。
6. **本版 TLS 校验收严**：如果内网用私有 CA，请确认其根/中间证书被正确标记为 CA，且都包含在信任链里。

## 八、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.347-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.347-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.347-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
