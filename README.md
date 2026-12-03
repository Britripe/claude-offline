# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.334` → `2.1.335`**（**125 条改动**）
> 本包只含 Claude Code 本体；模型配置直接写 `~/.claude/settings.json`（见第五节）

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.335-linux-x86_64.tar.gz` | 完整离线包（**188 MB**，解包后 410 MB） |
| `claude-offline-2.1.335-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含完整更新说明**） |

```
sha256 = d6bbb80dada104b1470be1fba40aab22886a7e55e6f13def1fa16673d3a0dfc3
```

---

# 第一部分：更新说明（2.1.334 → 2.1.335）

## 改动规模

| 指标 | 数值 |
|---|---|
| 二进制 | 417,153,592 → **420,069,944 B**（+2.8 MB） |
| changelog | **128 行 / 125 条** |

## ⭐⭐⭐ 与你（内网网关 + NFS + 企业托管）最相关的 6 条

| # | 变更 | 说明 |
|---|---|---|
| 1 | **修「盘返回 I/O 错误或超时时，启动会把 `~/.claude.json` 替换成默认设置」** | **NFS / 网络盘上的配置丢失**，已修 |
| 2 | **修「网关某个模型返回 `"display_name": null` 时 `/model` 一个网关模型都不显示」** | **直接命中你的网关** |
| 3 | **新增：`/login` 可走组织网关的 IdP 完成登录，支持 SSH 与无显示的 Linux** | **无头/SSH 环境登录网关**，以前做不到 |
| 4 | **修「MCP 服务器 5 分钟 OAuth 令牌在每次请求前都刷新」** → 短寿命令牌现在用其寿命的一半 | 内网 MCP + OAuth |
| 5 | **修「macOS 上 `NODE_EXTRA_CA_CERTS` 里的证书含空行时，沙箱 git 对所有 HTTPS 主机失败」** | 内网 CA |
| 6 | **修「托管设置 `forceLoginOrgUUID` 在组织 ID 写成大写时拒绝自己的组织」** | 企业托管设置 |

## ⚠️ 行为变更

| # | 变更 |
|---|---|
| 1 | **企业在 Anthropic Enterprise Admin Console 托管的组织：关闭 "Allow local MCP servers" 后，本地 MCP 服务器会被停掉**（除非管理员允许列表点名） |
| 2 | 管理员只启用插件时，托管设置审批对话框不再弹出 |
| 3 | computer use 授权改为 **2 小时无操作后失效**（剪贴板与系统快捷键 30 分钟），批准后最长 24 小时 |
| 4 | macOS 上在 `/mcp` 开启 computer use 现在会先弹对话框说明风险 |
| 5 | `ssh.bitbucket.org` 现在按 Bitbucket Cloud 对待（影响 teleport 匹配与 OTel 仓库属性） |
| 6 | 子代理进度摘要在 Bedrock (Mantle) 与 Claude Platform on AWS 上改为**从短笔记生成**，token 大幅下降 |
| 7 | `Read` 的 PDF 页面图像：钩子与脚本应在调用与 `PostToolUse` 运行期间读取，不能延后 |
| 8 | `/mcp enable` / `disable` 不带服务器名时改为打开 MCP 界面（要全改需输入 `all`） |
| 9 | headless 首次启动（`-p`/SDK）期间拉取的插件**可能要等到后续启动或 SDK reload 才加载** |

## 一、网关 / 认证 / 企业

- **修「网关 `display_name: null` 导致 `/model` 不显示任何网关模型」**
- **新增 `/login` 经 IdP 登录组织网关（SSH / 无显示 Linux 可用）**
- 修「托管 `forceLoginOrgUUID` 大写 ID 被拒」
- 企业管理：关闭本地 MCP 服务器开关后停掉本地 MCP
- 修「`/model` 在网关模型上相关错误」等

## 二、稳定性 / 数据安全

- **修「盘 I/O 错误/超时导致 `~/.claude.json` 被重置为默认」**
- 修「`/import` 会破坏非 UTF-8 保存的既有 `CLAUDE.md`」
- 修「`/terminal-setup` 拒绝更新含尾随逗号的 VS Code `settings.json`」
- 修「MCP 表单在可选文本框填了又清空后无法提交」
- 修「`claude stop` / `claude rm` 在后台服务刚死时无输出无效果」
- 修「worktree 退出问答选 Remove 时，删掉问答期间产生的文件或提交」
- 修「一次启动多个 worktree 隔离 agent 时报 `failed to read commondir`」
- 修「云/自托管/Remote Control 会话重启后，停在权限提示的回复又跑起来」
- 修「会话恢复后 vs code 显示 "Background shell command didn't finish"（监视已自行结束）」

## 三、显示 / 输出正确性

- 修「git `color.ui=always` 时，Claude 看到的 git status 里带终端颜色码」
- 修「git `diff.suppressBlankEmpty` 开启时 `/diff` 丢空行、行号错位」
- 修「云/Remote Control 会话的增删行统计漏掉以 `++`/`--` 开头的变更行」
- 修「`/context` 在 API 端点拒绝 tool search 后把 MCP 工具列为 deferred」
- 修「代码显示：CSS 模板字面量里 `${` 前断行、反引号前有 `~` 时行内代码格式丢失」
- 修「图表误读单元格（`(7`、`$1.2bn`、`1e-400`、无表头表格丢首行）」

## 四、新功能

| 项 | 说明 |
|---|---|
| **`/login` 经网关 IdP 登录** | SSH / 无显示 Linux 可用 |
| `claude mcp add --web` | 把远程 MCP 服务器加为 claude.ai connector（付费计划） |
| Tab 补全 | `/model`、`/effort`、`/mcp`、`/advisor`、`/tui`、`/color` 参数补全；这些菜单里 Enter 运行你输入的 |
| 点击查看文件 | 全屏（非 VS Code）、git 仓库、窗口 ≥110 列时，点回复里的文件路径可在旁边查看该行 |
| cloud 会话加载 `.claude/skills` 里的插件/mods | 用 `../` 越出插件目录的钩子会失败并可阻断 shell 命令 |
| `/claude-api harness-audit` | 找出为旧模型写的 agent harness 代码并给出 diff 建议 |
| `Interrupt` 钩子事件 | 回合被中断时触发，说明是人、其他会话还是系统停的 |
| `/access` | 查看你的 claude.ai 账号所属的验证计划 |
| Linux 桌面支持 `/desktop`、`claude --desktop` | |
| mods | `session.start` 里可调 `on()`；`session.stop` 增加 `source`/`via` |

## 五、Windows

- 新增托管设置 `disableWindowsBashCommandSplit`（Pro/Max：`true` 时保持 Bash 命令在单个参数里，长命令可能失败）
- 修「长 Bash 命令到 Git Bash 被截断」→ 现在整条到达或被拒绝并提示
- 修「`/terminal-setup`、`/insights` 报告 URL、`/setup-vertex` 在 Windows 上的路径问题」
- 修「Claude in Chrome 在 Claude Code 路径含非 ASCII 字符时连不上」

---

# 第二部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.335（原生二进制，400.6 MB） | 官方 CDN 产物，sha256 `bddfd854…d848` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = bddfd8542422b9ffa26d9d21e5cad439fa825a211ec471cbe36b79ba51fbd848
            size   = 420,069,944 bytes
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
sha256sum -c claude-offline-2.1.335-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.335-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.335 (Claude Code)
```

## 四、常用参数

```bash
bash install-offline.sh --link           # 省 400MB（符号链接，但离线包不能删）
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
- 若用沙箱且想免提示：加 `"sandbox": {"autoAllowBashIfSandboxed": true}`。
- 内网链路慢：可设 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS": "600000"`。

> **离线安装 ≠ 离线调用模型**。

## 六、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.335   # 二进制 400.6 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**407 MB**（含 5.9 MB 运行时）。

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
5. **本版修了 NFS I/O 错误导致 `~/.claude.json` 重置、网关 `display_name: null` 导致无模型可选**，建议升级。
6. 内网网关登录若走 IdP，本版 `/login` 可在 SSH/无显示环境完成。

## 九、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.335-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.335-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.335-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
