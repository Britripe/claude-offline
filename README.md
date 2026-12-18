# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.351` → `2.1.352`**（AOT 构建，**112 条改动**）
> 部署前请先看第一节的兼容性要求，以及第二节的**破坏性/行为变更**。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.352-linux-x86_64.tar.gz` | 完整离线包（**159 MB**，解包后 315 MB） |
| `claude-offline-2.1.352-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = 4be85d05b8203e13990192187cb39368fc04c010a64b2c4fed9fcb378fda8994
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
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError`；540 → 通过（339~352 均复检） |
| 内存 | `--version` ≈ 28 MB；`--help` ≈ 92 MB | `/usr/bin/time -v` |
| **`vm.overcommit_memory`** | **不能是 2** | 官方 changelog；本机为 0，未实测 |
| **seccomp** | 需允许 `personality` 系统调用 | 2.1.347 已修拦截时崩溃 |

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
| 5 | **内部 CA 证书（2.1.347 起更严）** | 根/中间证书须标记为 CA 且用途不限 |
| 6 | **代理规则要匹配 `/v1/messages` 前缀** | 见第二节行为变更第 1 条 |

## 五、上线前自检

```bash
ulimit -s                                    # 需 ≥ 540
cat /proc/sys/vm/overcommit_memory            # 应为 0 或 1
uname -r                                      # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1      # 应输出 sse4_1

./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.352-linux-x64 --version
# 期望: 2.1.352 (Claude Code)
```

---

# 第二部分：更新说明（2.1.351 → 2.1.352，112 条）

## ⚠️ 行为变更（与本机环境最相关）

| # | 变更 |
|---|---|
| 1 | **自定义证书 / TLS 设置下的 Pro/Max/Ultra 会话：部分模型请求改用 `/v1/messages/` 路径**；**代理规则应匹配 `/v1/messages` 前缀**。官方还预告：**2027-01-05 或之后**，所有经代理或自定义 CA 的付费订阅都会这样 |
| 2 | **auto 模式现在会阻断被安全检查标记的递归删除**，即使有 ask 规则覆盖（允许被拦命令后才会弹规则提示） |
| 3 | **超过 1 分钟的命令在有子代理消息时会转后台**（Bedrock/Vertex/Foundry 或关遥测时；`claude -p` 与自托管 runner 除外）；`PostToolUse` 钩子只看到空成功；`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` 可避免但关掉所有后台任务 |
| 4 | **全屏滚动加速默认关闭**（Terminal.app/Ghostty/Rex）；`wheelScrollAccelerationEnabled` 可开回 |
| 5 | **Artifact 发布上限提到 32 MiB**（原 23 MiB） |
| 6 | **`claude plugin list --json` 对 `.mcpb`/`.dxt` 服务器**也显示 `user_config` 占位符（同其他插件服务器） |
| 7 | **订阅 MCP 服务器事件**不再在 30 分钟后结束（Remote Control / VS Code / Desktop） |
| 8 | `claude remote-control` / `claude ultrareview` 的文件夹信任问题改为默认停在 No 的菜单 |
| 9 | **移除实验性的 `CLAUDE_CODE_ENABLE_XAA` MCP 登录**（`claude mcp xaa`、`--xaa`、`oauth.xaa`、`xaaIdp`）；改用 `/mcp` 的常规 OAuth |
| 10 | **Claude Desktop 的 Claude tab 在第三方提供商上，Sonnet 5.5 / Haiku 5.5 的自动压缩窗口改为 500K**（原 1M）；管理员可用 `autoCompactWindow` 改 |

## ⭐⭐⭐ 与你（网关 / 关遥测 / NFS / Linux / 中文输入）最相关的 10 条

| # | 修复 |
|---|---|
| 1 | **修「一条很长的消息导致之后每条消息都报 `Prompt is too long`」**（Bedrock/Vertex/Foundry **与网关**、**关遥测**时）—— 三点全中 |
| 2 | **修「超长会话的 transcript 涨到数 GB、恢复很慢」**（每次压缩都再存一份全部工具调用列表）—— **NFS 慢 + 磁盘** |
| 3 | **修「`ANTHROPIC_BASE_URL` 网关拒绝最新模型时，Default/opus/sonnet 每轮都失败」** → 现在回退到上一个模型 |
| 4 | **修「网关一次性返回整段输入（而非分片）时，工具调用因缺参数失败」** |
| 5 | **修「`claude -p` 结果只含回答最后一部分，或回复以 thinking 结束时什么都没有」** |
| 6 | **修「删除 worktree 时连带删掉挂载在其中的磁盘/文件夹的文件」（Linux 与 WSL）** —— 数据安全 |
| 7 | **修「家目录本身是 git 仓库时，下面每条 git 命令都每次询问」**（2.1.349 回归）—— NFS 家目录 |
| 8 | **修「输入带重音、日文、中文、韩文或西里尔字母的命令/技能名时 `/` 菜单关闭」** —— 中文输入 |
| 9 | **修「超长会话恢复时丢失较早对话」（headless / SDK / 云会话）** |
| 10 | **修「`claude purge` 删掉另一个相似路径项目的会话」**（如 `my_app` vs `my-app`） |

## 一、其他重要修复

- 修「`CLAUDE_CODE_SHELL` 是启动普通 `sh` 的包装脚本时，Bash 输出里出现 `builtin: not found`」（2.1.348 回归）
- 修「设置 shell 变量的 Bash 命令（如 `X=1; ls`）在会话早期短暂询问权限」（2.1.333 回归）
- 修「npm 更新在下载被截断时把能用的 Claude Code 换成起不来的那个」
- 修「`/clear` 后 Claude 工作时发的消息丢失」
- 修「按 Esc 后 Claude 被告知命令/编辑被拒，导致重复做一遍」
- 修「工作流 agent 在用量上限重置或恢复工作流后从头开始」→ 现在可从停止处继续
- 修「会话移到后台（`←` / `/background` / 退出对话框）时丢失未保存到磁盘的对话」
- 修「`claude --bg --resume <id>` 在首轮前重启时丢失对话」
- 修「Claude Desktop 会话覆盖 `~/.claude.json` 里已登录账号」，可能把同机终端/VS Code 会话切到别的账号或组织
- 修「另一程序启动 Claude Code 又在首个回答后立刻停止时把你登出」（登录续期期间）
- 修「从 claude.ai 同步的技能在另一会话续期登录后报 `Unknown skill`」；双账号登录时同步插件消失
- 修「续期后 claude.ai 连接器仍显示需要认证」
- 修「过期的 claude.ai 登录显示 `This session belongs to another account`」
- 修「已结束的订阅被报成 `Your organization has disabled Claude subscription access`」
- 修「部分订阅登录显示成 `Claude API`」；用量/花费归咎于组织
- 修「Claude apps gateway 会话默认用 Opus 4.7 / Sonnet 4.6 而非网关提供的最新版」
- 修「`claude --agent` 在 agent 的 `model: opus`（或其他家族）不可用时失败」→ 现在降级到较旧模型
- 修「`CLAUDE_CODE_EXTRA_BODY` 在某模型上关 thinking 时所有提示失败」
- 修「子代理的结果在另一 agent 发消息后丢失」（Bedrock/Vertex/Foundry 或**关遥测**）
- 修「被停的子代理启动的程序仍然存活」（同上条件）
- 修「被停的 teammate 仍在跑排队中的工具调用」
- 修「后台子代理在命令/Monitor 结束后不恢复」→ 现在主对话首轮结束前也会恢复
- 修「`/compact` 与自动压缩在经典渲染器里清掉屏幕上的消息」→ 现在保留在回滚区（屏幕阅读器模式除外）
- 修「全屏下编辑文件或滚走后返回，spinner 与计时冻结」（macOS/Linux）
- 修「tmux 3.7 里某些 emoji 后字母丢失；后台会话每次小改动都重绘整个窗格」
- 修「`source ~/.zshrc`/`~/.bashrc`（配置了 mise 时）后未知命令错误循环」
- 修「`PreToolUse` 钩子在托管设置里返回带多余字段的 `updatedInput` 时内置工具被拒」
- 修「由服务器托管设置启用的插件在 VS Code/桌面加载时缺 MCP 服务器/技能/agent」
- 修「服务器托管的 `autoCompactWindow` 在无缓存托管设置的会话里被忽略」
- 修「`/reload-plugins` 不重启启动失败的插件本地 MCP 服务器」
- 修「`/sandbox exclude` 在 `--settings` 打开沙箱时被拒」
- 修「Claude 在自动记忆关闭（`CLAUDE_CODE_DISABLE_AUTO_MEMORY` / `--safe-mode`）的恢复会话里仍存记忆」
- 修「`claude -p --input-format stream-json` 在空 `content` 用户消息跟在前一条回复后时报 prefill 错误」
- 修「`claude setup-token` 在窄终端里令牌带换行，复制后登录失败」
- 修「`/goal` 超出或未到轮次上限」
- 修「计划模式在 Claude 未保存计划时让你批准空白计划」
- 修「`/goal`、`!` 命令或 MCP 提示后的第一轮缺计划模式指令」
- 修「Claude 在发给它的连接器动作被新消息打断后重复执行（如发邮件）」
- 修「在 Opus 5.5+ 上回答 No 后 Claude 看不到命令为何被标记」
- 修「`claude -p --resume` 相关的会话恢复问题」

## 二、新增

| 项 | 说明 |
|---|---|
| **`/code-review --stack`** | 一次审查一个分支及其堆叠的分支，发现按分支分组；配 `--comment` 时各发现发给各自分支的 PR |
| **MCP 工具单参数级的 deny / ask 规则** | 例如 `mcp__github__create_pull_request(repo:acme*)` |
| **`pluginRedirects` 托管设置** | 组织把用户从某插件迁到其管理的市场里的审查副本，保留启用状态与非机密选项 |
| **`/diff` 新增仓库标签页** | 支持多仓库会话（如 `/add-dir` 加的） |
| **`sandbox.network.allowLocalPorts`**（macOS） | 允许沙箱命令连接指定 localhost 端口 |
| **Google Cloud（Anthropic 托管）上的 fast 模式** | Opus 5.5 与最新 Fable；被拒时回退标准速度（Claude Desktop 除外） |
| **`OTEL_LOG_TOOL_NAMES`** | 只记录 MCP/技能/插件名（不含输入）到 OTel 的 tool、`skill_activated`、`plugin_loaded` 事件 |
| **`CLAUDE_CONFIG_DIR` 以 `~` 开头的启动警告** | 它不会被展开，导致每个项目各有一个配置目录 |
| **`/doctor` 新警告** | macOS 文件监视服务内存过高、或 shell 启动很慢（即使没有启动文件） |
| **Rust 加入 `/claude-api` 技能** | Rust 项目里改用 Anthropic Rust SDK 而非 cURL |

## 三、VSCode / 云端 / 其他

- **VSCode**：约 11 项修复（登录到期前 3 天警告、提议编辑后 `string not found`、窗口重载丢失提示、`toUpperCase is not a function` 等）
- **Windows**：修「杀毒/备份/同步软件短暂锁住 transcript 时丢消息」「停掉 Monitor 或 `npm run` 后 `tail`/`grep`/开发服务器继续跑」「Glob/Grep 在子目录下找不到 `src/*.ts`」「后台会话每行向右移一列」
- **改进**：macOS 新版本上粘贴文本导致系统结束会话的可靠性；`/model` 在 Claude apps gateway 上显示网关提供的 Opus/Sonnet/Haiku 版本；`/mcp` 列出 `.mcp.json` 中待批准/被拒的服务器；网关/Bedrock/Vertex/Foundry 上 auto 模式对子代理动作的安全检查会读取你最近的消息
- **改进**：macOS/Linux 沙箱里 Node 的 `fetch`/`https`—— 连不上允许的主机时提示用 `NODE_USE_ENV_PROXY=1` 重试，且沙箱 auto-allow 接受它
- 自托管 runner 有破坏性变更（本包不涉及）

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.352（原生二进制，**305.1 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `8bc94a84…a2fa` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = 8bc94a846d365351c589c3e249b3c15de0f4fa7b17e32b903ad137d9cfdfa2fa
            size   = 319,918,768 bytes
```

> **下载方式**：从国内镜像下载（首次成功），再**按官方 manifest 逐字节校验通过**，并随包附带官方 `manifest.json`（2,101 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.352-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.352-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.352 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 305MB（符号链接，但离线包不能删）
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
- **网关拒收新增 beta 头（403）**：`"CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"`。
- 首次响应等待固定 5 分钟；要更久提高 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS"`。
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 网关改写 API 错误导致卡住时：加 `"CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE": "1"`。
- **2.1.345 起 `sandbox.autoAllowBashIfSandboxed` 不再自动放行沙箱 Bash**，无人值守需用显式规则。
- **本版起，若用 `CLAUDE_CONFIG_DIR` 且以 `~` 开头，启动时会警告**（它不会被展开）。
- **代理规则请写成匹配 `/v1/messages` 前缀**（本版起部分请求走 `/v1/messages/` 子路径）。

> **离线安装 ≠ 离线调用模型**。

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.352   # 二进制 305.1 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**311 MB**（含 5.9 MB 运行时）。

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
6. **本版修了「超长消息后每条都 Prompt is too long」「超长会话 transcript 涨到 GB」「网关拒绝最新模型导致失败」**，网关用户建议升级。

## 八、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.352-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.352-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.352-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
