# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.345` → `2.1.346`**（AOT 构建，**83 条改动**）
> 部署前请先看第一节的兼容性要求，以及第二节的**破坏性变更**。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.346-linux-x86_64.tar.gz` | 完整离线包（**152 MB**，解包后 301 MB） |
| `claude-offline-2.1.346-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = dd547b20b4eb8165af8adbf42c18e00c6bf1e4dc21253bda3cb0474d4fe977c7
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
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError`；540 → 通过（339/340/341/345/346 均复检） |
| 内存 | `--version` ≈ 28 MB；`--help` ≈ 92 MB | `/usr/bin/time -v` |
| **`vm.overcommit_memory`** | **不能是 2** | 官方 changelog；本机为 0，未实测 |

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

## 五、上线前自检

```bash
ulimit -s                                    # 需 ≥ 540
cat /proc/sys/vm/overcommit_memory            # 应为 0 或 1
uname -r                                      # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1      # 应输出 sse4_1

./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.346-linux-x64 --version
# 期望: 2.1.346 (Claude Code)
```

---

# 第二部分：更新说明（2.1.345 → 2.1.346，83 条）

## ⛔ 破坏性 / 需注意的变更

| # | 变更 | 影响 |
|---|---|---|
| 1 | **Linux：沙箱现在启动系统的 `bwrap` 与 `socat`，即使 PATH 上有别的同名程序** | 靠 PATH 覆盖这两个程序的做法失效；要换用 `sandbox.bwrapPath` / `sandbox.socatPath` |
| 2 | **Linux：沙箱内对隐藏的 `~/.ssh`、`~/.aws`、`~/.okta` 的写入，过去会静默丢失，现在多数会报错** | 有脚本依赖"写了但没生效"的行为需调整 |
| 3 | **沙箱（macOS/Linux）把 Claude Code 自身程序置为只读** | 若项目里安装 Claude Code 或 Agent SDK，需**在沙箱外**跑 `npm ci` 或更新该包 |
| 4 | **`claude mcp get` 现在隐藏 header / 环境变量里的密钥**（如 `Authorization`），显示 `[REDACTED]` | 读这些值的脚本会拿到 `[REDACTED]` |
| 5 | **`claude -p`（text/json 输出）在技能或自定义命令无法构建提示时退出码改为 1**（原 0） | 脚本化的成功判断需检查 |
| 6 | **auto 模式现在也检查 Claude 对你 `PreToolUse` / `PermissionRequest` 钩子所运行脚本的编辑** | 无人值守时可能多出询问 |
| 7 | **后台 MCP 工具结果超过 50,000 字符会写入文件**（省 context） | 需要原文的可由工具声明 `anthropic/maxResultSizeChars` 提高上限 |

## ⭐⭐ 与你（网关 / NFS / 沙箱 / 压缩）最相关的 8 条

| # | 修复 |
|---|---|
| 1 | **修「经网关（有自己的模型命名）恢复会话时，早先的 thinking 与 prompt cache 丢失」** —— **直接命中你的网关** |
| 2 | **修「`ANTHROPIC_AUTH_TOKEN` 里是网关令牌但不在网关模式时，启动会多一次计费请求」**；此类会话的花费警告改为等首个回复 |
| 3 | **修「大 `CLAUDE.md` 变更后长对话报 `Prompt is too long`」**，以及**模型到达输出上限时摘要末尾被截断** —— 压缩 |
| 4 | **修「沙箱里 Git over SSH 失败」**（当 `~/.ssh` 或其文件是符号链接，或 `allowRead` 同时列了 `~` 时，尽管已允许密钥） |
| 5 | **修「API 因其它原因（如 IP 被拦）拒绝时，却提示你去 `/login`」** —— 内网误诊 |
| 6 | **修「`@` 列表对含非英文字母、符号或空格的文件名附错文件或附不上」** —— 中文文件名 |
| 7 | **修「CRLF（Windows 换行）文件里，Grep 漏掉行尾匹配」** |
| 8 | **修「`timeout` 超过 10 分钟的命令在 `-p` / SDK / 云会话里被提前杀掉」** |

## 一、其他重要修复

- 修「在 `/compact`、`!` 命令上按 Esc，或 `/rewind` 到某条命令后，Claude 经常忽略你的下一条消息」
- 修「`/rewind` 的 "Summarize from here" 选到更早摘要之前的消息时丢失部分对话」
- 修「在 `claude agents` 删除后台会话时，连带删掉另一会话正在用、且有未提交改动的工作树」
- 修「云/自托管会话在按 Stop 后偶尔重跑旧消息」；Stop 不能结束自带节奏的 `/loop`
- 修「子代理启动 Monitor 后提前无结果结束，或恢复时丢失任务」
- 修「Claude 有时撤销你对它写过文件的编辑」（当你只提到其中几行）
- 修「它在桌面 App 里接受计划后 "Always allow" 规则又被问一遍」
- 修「`/model` 与 `/fast` 有时错报 fast 模式已开启」
- 修「终端安装时 `claude plugin install` 对官方插件在从未打开过 Claude Code 的机器上失败」
- 修「插件市场在 Bitbucket 迁到 ssh.bitbucket.org 后 SSH 失败」（含只信任其中一个域名的机器）
- 修「应用组织 effort 上限为 `low`/`medium` 时，在 `CLAUDE_CODE_EFFORT_LEVEL=auto`/`unset` 或数字 effort 下不生效」
- 修「`CLAUDE_CODE_EFFORT_LEVEL` …」等
- 修「`claude purge` 在无法读取 transcript 目录时报成功」→ 现在列出目录并退出 1
- 修「全屏选择时滚动/拖出边缘或缩小窗口，导致复制文本缺行或重复」
- 修「`/desktop` 在首条消息前运行失败」
- 修「fork 一个 `/btw` 旁问会重复提问」
- 修「`cp`/`sed` 只读技能、agent、命令、`--plugin-dir` 目录中的文件时也问权限」
- 修「`claude agents` 把恢复的后台会话显示两次」
- 修「MCP 表单等待时，输入光标跳出提示框」
- 修「mods 的浮动框遮住警告与排队消息」
- 修「Vertex AI 上模型 ID 不被识别时 Web 搜索报 400」
- 修「Bedrock 端点拒绝 `eager_input_streaming` 字段时带工具的请求失败」
- 修「把 Anthropic 网址当插件市场添加时的错误提示」→ 现在会指出应添加的官方市场
- macOS：修「钥匙串慢时启动报 `Not logged in`、远程 MCP 要求重新登录；输入密码后钥匙串又锁上」
- macOS：修「沙箱内 `sysctl` 对被允许的值（如 `hw.ncpu`）失败」
- Windows：修「PowerShell 5.1 里 Claude 管道给其它程序的脚本丢失第一条命令」；修「旧版 Windows Terminal 全屏鼠标悬停」
- Windows：修「终端添加的 MCP 服务器在 VS Code 同目录下缺失，反之亦然」
- 改进「npm 12 安装：当 npm 跳过 install 脚本时，错误里给出修复命令，`claude` 以 126 退出」
- 改进「Windows：PowerShell 命令在 Bedrock/Vertex/Foundry 与关遥测时启动更快」（`CLAUDE_CODE_DISABLE_SHELL_HEAD_START=1` 关闭）
- 改进「macOS 家目录搜索减少"访问其他 App 数据"提示」（内置 `rg` 跳过 `~/Library/Containers` 等）

## 二、新增

| 项 | 说明 |
|---|---|
| **`sandbox.allowNewRepositories`**（macOS） | 允许沙箱命令在项目内克隆或创建 git 仓库 |
| **`OTEL_LOG_SYSTEM_PROMPTS`** | 把自定义/追加的 system prompt 放进 OTel trace span（默认关） |
| **OTel 新增 `error.type`、请求设置、工具名** | 失败回合标记为 error —— **检查你统计 error 的看板/告警** |
| **`cc_entrypoint`** | 经 LLM 网关的请求里，`metadata.user_id` 会带 Claude Code 应用名；`CLAUDE_CODE_ATTRIBUTION_HEADER=0` 可去掉 |
| **`claude plugin uninstall` / `/plugin` 的密钥未删警告** | 提示保存的选项或密钥可能未删及后续动作 |
| VSCode：支持 MCP 服务器要求打开链接（如登录页） | 及旧外观下的表单 |

## 三、其他行为变更

- `OTEL_LOG_TOOL_DETAILS` 现在也会把提供给模型的工具名放进 trace span
- `claude plugin validate` 把 `bin/` 里的文件报告为 note 而非 warning（`--strict` 不再因此失败）
- AWS GovCloud 的 Bedrock（用 `ANTHROPIC_BEDROCK_BASE_URL` 指定主机时）会显示长文件写入过程（`CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING=0` 关闭）
- 自托管 runner 有多项变更（本包不涉及）
- VSCode：窗口重载中断的回合现在按你发送时的模式继续，而不是转到 Manual；用量条告警百分比对齐 claude.ai；修复约 12 项

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.346（原生二进制，**291.3 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `b76dfbed…0d06` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = b76dfbed1b73751a5485bb8d44ea15325854909ac82010a77143b6210c220d06
            size   = 305,488,744 bytes
```

> **下载方式**：国内镜像获取（本次 npm `latest` 已跟上 2.1.346），再**按官方 manifest 逐字节校验通过**，
> 并随包附带官方 `manifest.json`（2,101 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.346-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.346-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.346 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 291MB（符号链接，但离线包不能删）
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
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`，
  或精确设定 `"CLAUDE_CODE_MAX_CONTEXT_TOKENS": "<数值>"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 网关改写 API 错误导致卡住时：加 `"CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE": "1"`。
- 内网链路慢：可设 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS": "600000"`。
- **2.1.345 起 `sandbox.autoAllowBashIfSandboxed` 不再自动放行沙箱 Bash**，无人值守需用显式规则。

> **离线安装 ≠ 离线调用模型**。

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.346   # 二进制 291.3 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**298 MB**（含 5.9 MB 运行时）。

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
6. **Linux 沙箱改用系统 `bwrap`/`socat`**，若你用 PATH 覆盖过这两个程序，需改用 `sandbox.bwrapPath`/`sandbox.socatPath`。

## 八、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.346-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.346-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.346-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
