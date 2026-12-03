# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.335` → `2.1.336`**（**182 条改动**）
> 本包只含 Claude Code 本体；模型配置直接写 `~/.claude/settings.json`（见第五节）

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.336-linux-x86_64.tar.gz` | 完整离线包（**190 MB**，解包后 416 MB） |
| `claude-offline-2.1.336-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含完整更新说明**） |

```
sha256 = 45a8ed8a0cc8694cdb9fcb1cf1ca1d4c4eb5c72e31645e24eabeaa73a2de0e48
```

---

# 第一部分：更新说明（2.1.335 → 2.1.336）

## 改动规模

| 指标 | 数值 |
|---|---|
| 二进制 | 420,069,944 → **425,918,952 B**（+5.6 MB） |
| changelog | **185 行 / 182 条** |

## ⭐⭐⭐ 与你（NFS 慢盘 + 关遥测 + 网关）最相关的 6 条

| # | 变更 | 说明 |
|---|---|---|
| 1 | **修「`git status` 极慢的目录里，子代理与 `/clear` 各自首请求前等 30 秒」** | **NFS 慢仓库** |
| 2 | **修「退出 worktree 会话时在空白提示处挂住最多 10 分钟」**（git 慢或卡住时） | **NFS** |
| 3 | **修「Claude 编辑过的文件在慢盘/网络盘上时，消息开始要等数秒」**（或文件很大且被外部修改） | **NFS 直接命中** |
| 4 | **修「关遥测（未加载特性开关）时，恢复的会话崩溃/被杀后偶尔丢最后几条消息」** | **关遥测场景** |
| 5 | **修「2.1.335 的回归：会话偶尔停止响应且不报错」** | **回归修复**，值得升 |
| 6 | **修「HTTP MCP 服务器的变更通知流永不被确认时，工具出现前要等最多 25 秒」** | 内网 MCP |

## ⚠️ 行为变更

| # | 变更 |
|---|---|
| 1 | **auto 模式现在会审查更多 Bash 与 PowerShell 命令** |
| 2 | `/model` **不再列出已退役模型**（当前在用的除外） |
| 3 | 启动时 `--add-dir` 信任提示**回答 No 现在多数情况会「不带该目录启动」而非退出**（Esc 仍退出） |
| 4 | 托管钩子、托管 MCP 服务器与凭据助手**不再获得** Enterprise Admin Console 组织设置的 `ANTHROPIC_BASE_URL` |
| 5 | 状态栏的 `used_percentage` / `remaining_percentage` 改为**按自动压缩窗口计算**（与 `/context` 一致）；要看全窗口用 `total_input_tokens / context_window_size` |
| 6 | AWS GovCloud 的 Bedrock 连接在无 base URL 时改用 **FIPS 端点** |
| 7 | VSCode：`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 时**语音听写不可用**、云会话可能在聊天开始后被拒绝 |

## 一、稳定性 / 内存

- 修「编辑/覆写改变数千行时冻结；超长 diff 现在显示行数，Ctrl+O 可看完整 diff」
- 修「`/clear` 后、以及非全屏下压缩后，旧工具结果仍占内存」
- **改善内存占用**：恢复的终端会话、多 MCP 服务器或开 Remote Control 的会话、较长的 `claude -p` 与 SDK 会话、压缩过的会话、`/usage`
- 修「后台会话重启后重复工作」（Esc 停掉的回合、Esc 收回的提示、按设计结束的回合如 `/goal` 触及 Stop 钩子上限）
- 修「transcript 超过 5 MB 时会话里重复的权限答复导致已完成的工具调用再跑一次」
- 修「权限答复重复 / 队友被停后权限提示仍开着」
- 修「Windows：`%LOCALAPPDATA%\Temp\claude` 是 junction/符号链接时，Desktop Code 会话数小时内吃满内存的死循环」
- 修「macOS：移除超大 worktree 时冻结」
- 修「Windows：脚本与其启动的程序（如正在跑的 `rm`）在 Bash 命令被停后继续跑」

## 二、网关 / 企业 / 认证

- **新增：Enterprise Admin Console 组织的 Bedrock / Mantle / Agent Platform / Foundry 连接支持 `base_url`**
- **新增：为 Amazon Bedrock 代理提供 IdP 登录**（管理员注册 `/gateway-sign-in/callback` 后，你跑 `/login`）
- **`/status` 新增两行**：组织所选的 AWS profile；你的登录与自己的 `ANTHROPIC_BASE_URL` 的关系
- 新增托管设置 **`allowedAdminConsoleOrgUUIDs`**：登录后应用该组织设置，且**不像 `forceLoginOrgUUID` 那样禁止 API Key/Token**
- 修「IdP 登录时证书错误被报成网络问题」
- 修「`/setup-bedrock` 在 `AWS_BEARER_TOKEN_BEDROCK` 为空时无法验证 profile/密钥对」
- 修「Enterprise Admin Console 组织里，错误提示/`/voice`/`claude agents` 错误建议 `/login`」
- 修「托管设置的 OTel metric 时间性被忽略」（当控制台设置收集器时）

## 三、headless / `-p` / SDK

- 修「`claude -p` 在插件 npm registry 拒连或无法解析时，退出前等最多 30 秒」
- 修「`-p --resume` / `--continue` 在会话文件里的名字不是文本时失败」
- 修「headless 里输入的 `/mcp__server__prompt` 在服务器仍连接时被当普通文本发出」
- 修「Desktop/云/Remote Control 会话里启动的一次性 `claude -p` 要先等后台状态请求」
- 修「沙箱 Bash 工具里跑 `claude -p` 在控制台托管组织下被拒或延迟」
- 新增 **`BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`**：延长 SDK 与云会话中后台 shell 命令的默认时限（不影响前台超时）
- 新增 **`CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS`**：无人值守重试模式下，在部分用量上限处结束子代理等待而不睡到重置

## 四、其他重要修复

- 修「插件 MCP 服务器文件无法加载（如带 BOM）或某个条目非法时，`/plugin` 不报错」
- 修「`claude plugin update` 在未配置 SSH 的 GitHub 插件上失败」→ 现在回退 HTTPS
- 修「`claude plugin update` 在市场无法刷新时却说已是最新」
- 修「`/reload-plugins` 后插件的钩子偶尔丢失」
- 修「空提示上 vim 的 `ciw`/`ciW` 什么都不做，导致接着输入的文本被当 vim 命令执行」
- 修「缩短的命令输出偶尔以颜色码片段结尾并以文本显示」
- 修「WebFetch 在代理用自己的页面回答域名安全检查时，把域名报为被阻止」
- 修「WebFetch 对无数据站点等一分钟以上」→ 30 秒放弃；`CLAUDE_CODE_WEBFETCH_SILENCE_MS` 可调（0 关闭）
- 修「`/install-github-app` 给提交信息加引号」
- 修「Team/Enterprise 成员接近月度花费上限时终端不告警」
- 修「`/passes` 与 guest pass 提示显示错误的使用/剩余数量」
- 修「`claude -p` 在 `-p` 模式下…… 等」
- **改善 Glob 速度**：像 `src/**/*.ts` 这样点名文件夹的模式只搜索该文件夹
- 修「完整屏幕模式偶尔需要点两次按钮和 mod 绘制的链接」
- Windows：2.1.335 的长命令/路径提示/工作目录修复**扩展到 Team、Enterprise 与 API Key**；`disableWindowsBashCommandSplit` 可关闭命令拆分
- VSCode：约 70 条修复与改进（new look 交互、登录、标签页、云会话等）

---

# 第二部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.336（原生二进制，406.2 MB） | 官方 CDN 产物，sha256 `5d340416…26da` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = 5d3404165dbce2799e52375361a3704151c927cdb1c7d2b42ec7847aa21f26da
            size   = 425,918,952 bytes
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
sha256sum -c claude-offline-2.1.336-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.336-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.336 (Claude Code)
```

## 四、常用参数

```bash
bash install-offline.sh --link           # 省 406MB（符号链接，但离线包不能删）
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
- WebFetch 卡住：`"CLAUDE_CODE_WEBFETCH_SILENCE_MS": "30000"`（0 关闭该限制）。
- 若用沙箱且想免提示：加 `"sandbox": {"autoAllowBashIfSandboxed": true}`。
- 内网链路慢：可设 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS": "600000"`。

> **离线安装 ≠ 离线调用模型**。

## 六、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.336   # 二进制 406.2 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**413 MB**（含 5.9 MB 运行时）。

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
5. **本版修了 NFS 慢盘的 30 秒/10 分钟等待、关遥测时恢复会话丢消息、以及 2.1.335 的"无响应"回归**，建议升级。
6. 升级后留意：**auto 模式会审查更多 Bash/PowerShell 命令**；`/model` 不再列已退役模型。

## 九、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.336-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.336-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.336-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
