# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.352` → `2.1.353`**（AOT 构建，**137 条改动**）
> ⚠️ 本版有一条**网关认证行为变更**（`x-api-key`），请先看第二节第 1 条。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.353-linux-x86_64.tar.gz` | 完整离线包（**161 MB**，解包后 319 MB） |
| `claude-offline-2.1.353-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = c11a24d470f7084997210b7e75b78ed0fe21fdc2a98d3d92600920a18f91a827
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
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError`；540 → 通过（339~353 均复检） |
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
| 6 | **代理规则要匹配 `/v1/messages` 前缀** | 2.1.352 起部分请求走 `/v1/messages/` 子路径 |
| 7 | **`x-api-key` 行为变更（本版）** | 见第二节第 1 条 |

## 五、上线前自检

```bash
ulimit -s                                    # 需 ≥ 540
cat /proc/sys/vm/overcommit_memory            # 应为 0 或 1
uname -r                                      # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1      # 应输出 sse4_1

./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.353-linux-x64 --version
# 期望: 2.1.353 (Claude Code)
```

---

# 第二部分：更新说明（2.1.352 → 2.1.353，137 条）

## ⚠️ 行为变更（与本机环境最相关）

| # | 变更 |
|---|---|
| 1 | **`x-api-key` 头的行为变了**：用了 `ANTHROPIC_AUTH_TOKEN` + 自定义 `ANTHROPIC_BASE_URL` 时，**只有 `ANTHROPIC_API_KEY`、`apiKeyHelper` 或自定义头才会设置它**。**若你的代理返回 401，请显式设置其中一个** |
| 2 | **网关的托管设置打开 `sandbox.autoAllowBashIfSandboxed` 时，现在会请求批准** |
| 3 | **自定义证书 / TLS 设置下的 Pro/Max/Ultra 会话：部分请求改用 `/v1/messages/` 路径** → 代理规则应匹配 `/v1/messages` 前缀（官方预告 2027-01-05 后会全面如此） |
| 4 | **原生安装（`claude install`）：从 2027-01-06 起，发布渠道回退到早于 2.1.353 的版本时，客户端会留在当前版本**（仍可用 `claude install <version>` 装指定版） |
| 5 | **auto 模式现在把你的阻断规则（`permissions.deny`、`autoMode.soft_deny`、`autoMode.hard_deny`）展示给 Claude**（所有提供商），减少撞规则 |
| 6 | **用户设置里的 `disableAllHooks`、`disableSkillShellExecution`、`"skipWebFetchPreflight": false` 现在优先于项目的 `.claude/settings.json`**（但低于 `settings.local.json`） |
| 7 | **`mcp_tool` 钩子在服务器连接/会话丢失时可能阻断被守卫的动作**；要放行设 `"onFailure": "continue"` |
| 8 | **MCP 链接登录完成后需在终端确认**（默认停在 No）；无法询问的会话会被送去 `/mcp` |
| 9 | **`claude plugin disable --all` 不再关掉默认启用的内置插件** |
| 10 | **启动时的文件夹信任对话框简化**：只显示要信任的文件夹/仓库、一条警告和文档链接 |
| 11 | Chat 渲染：网页抓取显示为单个工具调用；动画跟随 macOS「减弱动态效果」；对话框（`/model` 等）会变暗背景；不可见字符显示为 `U+` 码（第三方提供商除外，可用 `CLAUDE_CODE_SHOW_HIDDEN_CHARACTERS=0` 关闭） |
| 12 | Web 端：云会话连接只支持 DSA/原始 Diffie-Hellman 的服务器被弃用，**2027-01-04 起断连** |

## ⭐⭐⭐ 与你（网关 / 关遥测 / NFS / Linux / 中文输入）最相关的 10 条

| # | 修复 |
|---|---|
| 1 | **修「经使用 `Proxy-Connection: close` 或不带 ALPN 的代理时，组织策略与托管设置加载失败」** —— **内网代理直接命中** |
| 2 | **修「在 Bedrock/Vertex/Foundry 或关遥测时，排队的消息、后台任务报告或 `/goal` 会重启你已停掉的工作」** |
| 3 | **修「长会话中，附件图片/文件在较新工具截图前被丢掉」**（Bedrock/Vertex/Foundry 与网关） |
| 4 | **修「链接如 `http://localhost:3000` 后紧跟中文/日文/韩文时被截断」** —— 中文 |
| 5 | **修「vim 模式把拉丁单词和相邻的中日韩文字当成一个词」** —— 中文 |
| 6 | **改进「关遥测 / 云厂商下的自动压缩」**：代码或非英文文本时不再启动过晚 |
| 7 | **修「Grep/Glob 在会话目录、或作为 `path` 给的网络/WSL 目录不存在时报 `No files found`」** —— NFS/WSL |
| 8 | **修「大仓库索引中 `/clear` 后 `@` 找不到文件，或项目 `.claude` 里某目录 I/O 错误时也找不到」** —— NFS |
| 9 | **修「登录文件（如 `~/.bash_profile`）用 `exec` 启动另一个 shell 时 Bash 命令永不运行；`module load`/`spack load` 报 command not found」** —— Linux 服务器/HPC |
| 10 | **修「`claude -p` 与 SDK 在回复中途切到回退模型时返回空结果」** |

## 一、其他重要修复

- 修「Claude 用**嵌套很深的工具输入**调用后，后续每条消息都报 API 错误」
- 修「系统提示只有空白时每轮都 400」
- 修「`--tools ""` 关闭所有工具时 Claude 编造工具调用与测试结果」
- 修「MCP 工具调用因 `transport dropped mid-call` / `connection closed` 失败」（仅 HTTP 服务器通知流断掉时）
- 修「Claude Code 在重启后不重连返回 `Invalid session ID` 等错误的 HTTP MCP 服务器」
- 修「HTTP 服务器拒绝另一请求凭据时，某 MCP 工具调用可能执行两次」
- 修「MCP 工具列表变更被漏掉；较旧工具列表迟到时新工具消失」
- 修「`Stop` 不结束等待服务器重启的 MCP 调用」，以及云/SDK/Remote Control 会话里被消息打断后仍在跑的 Bash
- 修「`find` 命令同时用 `-prune` 和 `-delete` 时删掉被剪枝目录里的文件（Linux/macOS）」→ 现在拒绝执行
- 修「`/rewind` 覆盖或删除只有上一段对话编辑过的文件」（`/resume` 进没有检查点的对话）
- 修「`/rewind` 在 macOS/Windows 恢复错文本」；恢复的会话跳过你撤回的提示改过的文件
- 修「Claude 覆盖你对小文件的已保存编辑」（`@` 提及其中几行时）；读取 Jupyter 时你保存的改动被覆盖
- 修「`claude purge` 删掉与相似命名项目共享的记忆和其他文件」→ 现在保留并列出
- 修「沙箱命令在服务器先关连接时（如 Python `urllib`）丢失 HTTPS 下载的末尾」
- 修「终端关闭时会话仍在移到后台，后台命令被停」
- 修「Ctrl+X Ctrl+K 停后台 agent 时漏掉已完成的后台命令与 agent 结果」
- 修「对话中后来的每条消息都失败」；修「工具调用后的短 `sleep`/Playwright `browser_wait_for` 未等完就执行」
- 修「auto 模式在 Opus 5 上安全检查失败而拒绝动作」
- 修「设置拒绝内置 `WebSearch`/`WebFetch` 时，auto 模式不用 MCP 的 web search/fetch」
- 修「切换到 auto 模式后，已排队未开始的读取/搜索仍在要批准」
- 修「钩子改了某调用后被 auto 模式拒绝一次，Claude 必须重发」
- 修「权限提示不显示 auto 模式为何询问文件/Chrome/工作流」
- 修「`SubagentStop` 钩子无法阻止通过 `SubagentHandback` 汇报的子代理」
- 修「`FileChanged` 钩子在 Bash 命令结束于项目外目录后不再触发」
- 修「会话有很多工具/很大指令文件时，空闲压缩每次暂停都重复且几乎没释放」
- 修「插件市场/安装/更新在 git 配了 Git LFS 但没装 `git-lfs` 时失败」
- 修「长按 Enter 在 `/plugin` 等菜单里误装了插件」
- 修「`claude plugin install --config` 保存新选项后只说 already installed」
- 修「`claude plugin validate --strict` 放过扩展名不对的 `commands`/`outputStyles`/`workflows` 文件」
- 修「启动时按 Ctrl+C（或 macOS 长按退出）在续期登录期间把你登出」
- 修「macOS 上 `CLAUDE_CONFIG_DIR` 设在用户设置里时，启动时不读取已保存登录」
- 修「组织升到 Enterprise 后一直停在 Team 计划，需下次 `/login`」
- 修「web 搜索把允许/禁止站点写成 URL 或 `*.example.com` 时失败」
- 修「WebFetch 把 `http://` 切到 HTTPS 却不说明」
- 修「`@` 在索引大仓库过程中 `/clear` 后找不到文件」
- 修「无提交的 git 仓库里后台会话无法编辑文件」→ 现在先直接编辑
- 修「`ultrathink` 在提示以文件路径开头时被忽略」
- 修「`claude install` 被 Ctrl+C 打断却报成功」（现在退出码 130）
- 修「`claude doctor` 在自带 ripgrep 失败时却报搜索 OK」
- 修「云定时任务列表漏掉第 20 个之后的」
- 修「`/run-skill-generator` 在 monorepo 根启动时漏掉 App 已有的 run skill」
- 修「子代理带 `memory` 与 `isolation: worktree` 时在父会话目录留空 memory 目录」
- 修「沙箱网络提示在排队命令/消息/队友报告后消失」
- 修「全屏下在沙箱提示显示时点击被拦命令、调整窗口或打开后台会话导致崩溃」
- 修「`claude agents` 把长问题截成一行；第二个问题在第一个回答后消失」
- 修「本该给 Claude 的指令出现在沙箱阻断命令的输出里」
- 修「从 Windows Terminal 启动的 WSL 会话颜色 washed-out」
- 修「非英文文本被 `pbcopy` 复制后在 Claude Desktop 粘贴乱码」
- 修「`/diff` 给每个新建文件多算一个空行；标签过长被截断到看起来相同」
- 修「`/stats` 项目符号颜色与图表不符；行内代码忽略自定义主题的 `permission` 颜色」
- 修「macOS Terminal 屏幕阅读器跳过短回复、只读部分建议、不报新权限模式」
- 修「Windows NVDA 跳过 yes/no 问题的一部分」
- 修「`TaskUpdate` 对仍在被阻塞的任务不警告」
- 修「`$.config.set` 设置的主题要重启才生效」
- 修「Remote Control：工作时发的 `/usage`、`/goal`、`/rename` 只在回合结束后才显示答案」
- 修「**关遥测时**（`DISABLE_TELEMETRY`/`DO_NOT_TRACK`）Remote Control 回复只在完成后才出现，而不是边写边显示」
- 修「Remote Control 的阻断提示在连接晚于提示出现时不送达其他设备」

## 二、新增 / 改进

| 项 | 说明 |
|---|---|
| **MCP 服务器的技能** | 正式可用（GA） |
| **`claude -p --output-format json` 新增 `earlier_results`** | 后台工作开启新回合时，之前各轮的答案 |
| **`ctrl+x d`** | 拒绝被拦的站点或命令并继续下一个提示 |
| **全屏缩略图（Ghostty/kitty）** | 第三方提供商除外；`CLAUDE_CODE_IMAGE_THUMBNAILS=0` 关闭 |
| **全屏链接悬停显示地址 / 按钮手形指针**（Ghostty/kitty/foot） | 第三方除外 |
| **Opus 4.1 退役警告** | Bedrock 2027-01-08 退役；Vertex 已于 2026-09-14 退役 |
| **`claude doctor` 新增** | Chrome 章节（显示组织策略是否禁用并指出策略键）；Linux/macOS 的 Windows 风格沙箱路径警告；托管 `sandbox.enabled: false` 关闭你自己沙箱设置的警告 |
| **改进 Bash 权限提示** | 单独 `rm -r` 带相对路径（如 `rm -rf build`）会显示命令运行的目录 |
| **改进 auto 模式拦截提示** | 显示 Claude 对命令的描述，且仅在 auto 模式给出原因时出现 |
| **改进工作流** | 云/Remote Control 会话重启后可自行继续；恢复时不再重跑乱序完成的 agent |
| **改进 CPU 占用** | 一个回合内，尤其是权限规则很多时 |
| **改进 `/claude-api` 技能** | 增加 C# 的 Managed Agents、Ruby/Rust 的 batch 与 files 指南 |
| **改进 `claude --resume`** | 桌面 App 给 Claude 的备注合并成一行，不再显示成你的消息 |

## 三、VSCode / 其他

- **VSCode**：约 14 项修复/改进（`/plugin install <plugin>@<marketplace>`、登录过期后 MCP/SessionStart 每分钟重跑、慢远程连接的 diff、关闭遥测时列标签/读最近终端命令的工具也可用、Anthropic Console 登录不再默认创建 API key 等）
- **Windows**：修「2.1.348 回归：慢 Git 仓库里停掉命令后脚本移动文件失败」
- **Code Review**：不再找编译器/类型检查器能发现的错误；成本 CSV 新增 "Pull request" 视图
- **自托管 runner**：`claude self-hosted-agent-proxy`（Linux beta）、`--hide-token-from-sandbox`；修复 auto 模式经网关 403 时用旧模型（2.1.352 回归）；有破坏性 git 读取变更（本包不涉及）

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.353（原生二进制，**309.3 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `6c8bbf41…f399` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = 6c8bbf41f69362e84ab62bfc261cd6d191de8c8c004fe4c4a93774e4c08df399
            size   = 324,371,120 bytes
```

> **下载方式**：从国内镜像下载（首次成功），再**按官方 manifest 逐字节校验通过**，并随包附带官方 `manifest.json`（2,123 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.353-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.353-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.353 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 309MB（符号链接，但离线包不能删）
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

- **本版注意**：用 `ANTHROPIC_AUTH_TOKEN` + 自定义 `ANTHROPIC_BASE_URL` 时，**`x-api-key` 头不再自动带**；若代理要它，请额外设 `ANTHROPIC_API_KEY` 或用 `customHeadersHelper`。
- 网关需要短期令牌时可用 `customHeadersHelper`（2.1.341 起）。
- **网关拒收新增 beta 头（403）**：`"CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"`。
- 首次响应等待固定 5 分钟；要更久提高 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS"`。
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 网关改写 API 错误导致卡住时：加 `"CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE": "1"`。
- **2.1.345 起 `sandbox.autoAllowBashIfSandboxed` 不再自动放行沙箱 Bash**，无人值守需用显式规则。
- **代理规则请写成匹配 `/v1/messages` 前缀**（2.1.352 起部分请求走 `/v1/messages/` 子路径）。

> **离线安装 ≠ 离线调用模型**。

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.353   # 二进制 309.3 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**316 MB**（含 5.9 MB 运行时）。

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
6. **本版修了内网代理、网关附件、关遥测时任务被重启、中文链接/输入等问题**，建议升级。

## 八、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.353-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.353-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.353-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
