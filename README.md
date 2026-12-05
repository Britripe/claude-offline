# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.336` → `2.1.337`**（**120 条改动**）
> 本包只含 Claude Code 本体；模型配置直接写 `~/.claude/settings.json`（见第五节）

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.337-linux-x86_64.tar.gz` | 完整离线包（**191 MB**，解包后 418 MB） |
| `claude-offline-2.1.337-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含完整更新说明**） |

```
sha256 = 2799414345a2ac90511be30b80aa0a3e6b79d25db91ca9c32f8037b5c300078a
```

---

# 第一部分：更新说明（2.1.336 → 2.1.337）

## 改动规模

| 指标 | 数值 |
|---|---|
| 二进制 | 425,918,952 → **428,306,920 B**（+2.3 MB） |
| changelog | **123 行 / 120 条** |

## ⭐⭐⭐ 与你（NFS 慢盘 + 关遥测 + 网关）最相关的 8 条

| # | 变更 | 说明 |
|---|---|---|
| 1 | **修「`git status` 慢的目录里，压缩后 Claude 丢失 git 分支与状态」** | **NFS 慢仓库** |
| 2 | **修「后台会话只是启动慢，却被 "Session not responding" 重启」** | 慢盘/慢机器 |
| 3 | **改进「第三方提供商或关遥测时，压缩后的 MCP 工具调用」** —— Claude 现在知道之前加载过哪些工具并能重新加载 | **关遥测直接命中** |
| 4 | **改进网关/云厂商/自托管 runner 上的 auto 模式**：安全检查被拒或可能被阻断时，Claude 或会话错误会说明原因与谁可修 | **网关** |
| 5 | **修「`--allowedTools` / `--tools` 含旧工具名或裸 `*` 时启动中止」（2.1.333 的回归）** | 回归修复 |
| 6 | **Windows：修「Git Bash 里长 Bash 命令被截断」**，并改进错误提示与 `cd` 到临时目录（**Bedrock / Vertex / Foundry / 网关登录 / 关遥测**场景） | 关遥测 |
| 7 | **修「API 拒绝 advisor 模型时，每条消息都失败」** → 现在去掉 advisor 重试 | 网关/模型 |
| 8 | **改进「传输中被破坏的流式回复」的检测**，减少用不完整输入执行工具调用 | 内网链路不稳 |

## ⚠️ 行为变更

| # | 变更 |
|---|---|
| 1 | **`claude -p` 与 SDK 在 auto 模式无法检查某动作时，以 `is_error: true` 结束并退出码 1**；`CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 可关闭 |
| 2 | 会话里的警告/错误/提示**统一以 `∷` 开头**，便于与 Claude 的回复区分 |
| 3 | **auto 模式在 VS Code / Desktop Code tab / 后台代理里安全检查跑不起来时，改为「请你批准多数动作」**（原来是直接拒绝） |
| 4 | `claude plugin configure`、`claude plugin install --config`、`/plugin install` **拒绝为组织禁用的插件设置选项** |
| 5 | `←` 与 `/background` **拒绝使用 shell 里 `CLAUDE_CODE_OAUTH_TOKEN`、而保存的登录属于另一组织**的会话 |
| 6 | `allowedMcpServers` **不再屏蔽 Claude Code 自带的 Artifacts 服务器**（`deniedMcpServers` 与组织的 Artifacts 设置仍生效） |
| 7 | 登录 Enterprise Admin Console 组织后，**保留本机的托管允许规则与默认模式**，以及状态栏与 MCP 服务器列表（除非控制台自带） |
| 8 | 对话框更紧凑（文本框无边框、输出风格与主题菜单更短） |

## 一、稳定性 / 内存

- **改善**终端、桌面 App 与 VS Code 会话、`claude -p` 的**内存占用**
- 修「长 diff 含制表符或数千小片段、关闭语法高亮时冻结」
- 修「长按 `!` 命令粘贴两次导致重复执行」
- 修「工作流脚本…」等
- 修「Code Mode 脚本大量 MCP 调用时的内存」
- 修「`/code-review` 在超过 150,000 字节、目录名含括号、或大仓库某些目录里跳过 REVIEW.md 规则」
- 修「全屏模式里刚出现 tab/链接/建议/agent 行时的点击被忽略」
- 修「会话从 agents 视图返回、`/tui`、恢复后，压缩前的消息在全屏里消失」
- 修「transcript 搜索在长消息深处开始时崩溃」
- 修「提交反馈/`/bug`/`/share` 卡在 "Submitting report…" 并丢失输入」

## 二、网关 / 认证 / 企业

- **改进网关上的 auto 模式**（见上第 4 条）
- 修「API 拒绝 advisor 模型导致每条消息失败」→ 去掉 advisor 重试
- 修「登录到控制台托管组织的 Amazon Bedrock 代理后消息被拒」→ 现在可重启进入会话
- 修「`claude auth login` 在令牌续期慢时丢失新登录」
- 修「控制台托管组织下缺失花费上限警告与 `/usage` 里的上限」
- 修「Artifact 工具的登录错误在 LLM 网关后建议取消会话所需的凭据」
- 修「从 VS Code / Desktop / Remote Control 登录 MCP 服务器时，删掉另一会话仍有效的登录」

## 三、headless / `-p` / SDK

- **auto 模式无法检查动作时以 `is_error: true` + 退出码 1 结束**（可用环境变量关闭）
- 修「`--model default` 在 Bedrock (Mantle) 上、最新 Opus 未启用时 headless 运行失败」
- 修「插件由 `claude plugin install` 在另一终端或 SessionStart 钩子装好后，已开会话需 `/reload-plugins`」→ 现在可直接加载
- 修「`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 时终端标题缺失」→ `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` 可停掉这些请求

## 四、其他重要修复

- 修「`/diff` 在 `color.ui`/`color.diff` 为 `always` 时显示 "No diff content" 而不是变更」
- 修「worktree 会话与子代理拒绝提到 `tests/eval`、`x/source` 这类路径/分支名的命令」
- 修「fork 仍在进行中的会话后，`/loop` 与会话级定时任务跑两次」
- 修「因对话中较早一条消息被标记，后续多条消息被阻断」（多例）
- 修「云会话在用量上限时为每条新通知发一次被拒请求」
- 修「后台会话从 Terminal.app 挂载时触发控制 Terminal 的 macOS 提示」
- 修「macOS computer use 无法输入以换行结尾的多行文本」
- 修「点击回复里的文件路径，在 Claude 换目录后显示 "File could not be read"」
- 修「只读的 IDE 扩展/桌面助手进程出现在 `/list-agents` 与 `claude agents` 里」
- 修「`/feedback` 忽略点击、建议发送过大 transcript」
- 新增 **`/plugin install <git 地址>`**：直接贴 `git@`、`https://` 或 `owner/repo` 安装插件
- 改进「点击路径打开的文件」：滚到末尾、`ctrl+x tab` 可键盘滚动与关闭
- VSCode：约 25 条修复与改进

---

# 第二部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.337（原生二进制，408.5 MB） | 官方 CDN 产物，sha256 `e102f575…e282` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = e102f5752019657477a0f39f9c8eed2bab7bf99e6adbbe4be10f939a8990e282
            size   = 428,306,920 bytes
```

> **下载方式**：国内镜像获取（首次成功），再**按官方 manifest 逐字节校验通过**，
> 并随包附带官方 `manifest.json`（2,101 B）。

## 二、目标机要求

| 项 | 要求 |
|---|---|
| 架构 / 系统 | **Linux x86_64** |
| **glibc** | **无要求** —— 跑在自带运行时上（内核 ≥ 2.6.32） |
| **图形界面** | **不需要** —— 纯 CLI |
| 系统 Node | **不需要** |
| 必备命令 | 安装：`bash`、`tar`、`gzip`、`sha256sum`；运行：任意 `/bin/sh` |
| root | **不需要** |
| 网络 | 安装**不需要**；运行时需要能访问你配置的模型端点 |

> 已实测：用 tmpfs 一次性盖住系统 `/usr/lib/x86_64-linux-gnu` 与 `/usr/lib64`
> （掩蔽后两处条目数均为 0，系统 ELF 全部无法启动 —— `/usr/bin/true` 退出码 127）后，
> Claude Code 靠随身运行时里的 loader 仍能正常运行。
> 启动器 shebang 是 `#!/bin/sh`（实测 `dash` 可跑，目标机不必装 bash）。

## 三、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.337-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.337-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.337 (Claude Code)
```

## 四、常用参数

```bash
bash install-offline.sh --link           # 省 408MB（符号链接，但离线包不能删）
bash install-offline.sh --system-glibc   # 用目标机 glibc（需 ≥2.26）
bash install-offline.sh --force          # 覆盖已安装（会先备份）
bash install-offline.sh --no-path        # 不改 shell rc
```

## 五、配置模型端点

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

- `ANTHROPIC_BASE_URL` 必须**内网可达**。
- 若网关用 API Key，键名换成 `ANTHROPIC_API_KEY`。
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`，
  或精确设定 `"CLAUDE_CODE_MAX_CONTEXT_TOKENS": "<数值>"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 网关改写 API 错误导致卡住时：加 `"CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE": "1"`。
- 无人值守时若不想因 auto 模式无法检查而失败退出：`"CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR": "1"`。
- 若用沙箱且想免提示：加 `"sandbox": {"autoAllowBashIfSandboxed": true}`。
- 内网链路慢：可设 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS": "600000"`。

> **离线安装 ≠ 离线调用模型**。

## 六、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.337   # 二进制 408.5 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**415 MB**（含 5.9 MB 运行时）。

## 七、卸载

```bash
rm -rf ~/.local/share/claude ~/.local/bin/claude ~/.claude.json
# 想连模型配置一起清：rm -rf ~/.claude
# 再删掉 ~/.bashrc 里 "# >>> claude-code >>>" ~ "# <<< claude-code <<<" 之间的行
```

## 八、注意事项

1. `claude` 首次交互运行会尝试登录 Anthropic 官方账号；内网请改用 API Key + 自建 `BASE_URL`。
2. 随身运行时只解决 **glibc 版本**问题，不改变架构与内核要求（x86_64、内核 ≥ 2.6.32）。
3. 已自动写入 `DISABLE_AUTOUPDATER=1` 与 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`。
4. **升级**：`bash install-offline.sh --force`（先备份旧目录），`~/.claude/settings.json` 会沿用。
5. **本版修了 NFS 慢盘的 git 状态丢失、慢启动被误判重启、关遥测时压缩后的 MCP 工具、以及 2.1.333 的 `--allowedTools` 回归**，建议升级。
6. 升级后留意：**`-p`/SDK 在 auto 模式无法检查动作时会以非零码退出**（脚本化调用需注意）。

## 九、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.337-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.337-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.337-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
