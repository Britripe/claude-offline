# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.347` → `2.1.348`**（AOT 构建，**104 条改动**）
> ⚠️ **2.1.347 引入了多个回归，本版集中修复** —— 如果你正用 2.1.347 且经网关访问，**强烈建议升级**。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.348-linux-x86_64.tar.gz` | 完整离线包（**156 MB**，解包后 310 MB） |
| `claude-offline-2.1.348-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = c1ccad1968e7774c95e14f2d12c6b5ee0a3d3af82769789f2fc3402ce79fc08d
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
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError`；540 → 通过（339~348 均复检） |
| 内存 | `--version` ≈ 28 MB；`--help` ≈ 92 MB | `/usr/bin/time -v` |
| **`vm.overcommit_memory`** | **不能是 2** | 官方 changelog；本机为 0，未实测 |
| **seccomp** | 需允许 `personality` 系统调用 | 2.1.347 已修拦截时启动崩溃 |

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

## 五、上线前自检

```bash
ulimit -s                                    # 需 ≥ 540
cat /proc/sys/vm/overcommit_memory            # 应为 0 或 1
uname -r                                      # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1      # 应输出 sse4_1

./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.348-linux-x64 --version
# 期望: 2.1.348 (Claude Code)
```

---

# 第二部分：更新说明（2.1.347 → 2.1.348，104 条）

## ⭐⭐⭐ 先看：**4 个 2.1.347 回归修复（网关/内网用户直接受益）**

| # | 回归 | 修复后 |
|---|---|---|
| 1 | **网关或云代理拒收新的 beta 头（403 里点了该头名）导致每条消息都失败** | ✅ 已修（回归 2.1.347） |
| 2 | **经网关时 auto 模式在遇到无法解释的 400/422 后，把同一条消息重发最多 13 次** | ✅ 已修（回归 2.1.347） |
| 3 | **非 auto 模式下恢复的会话，若网关后的非 Claude 模型需要之前的 thinking，则每条消息 400** | ✅ 已修（回归 2.1.347） |
| 4 | **部分 HTTP MCP 服务器在短暂断网后丢失全部工具** | ✅ 已修（回归 2.1.347） |

> 另：**auto 模式在 2.1.346 的回归**（`PreToolUse`/`PermissionRequest` 钩子提到 `package.json` 就拒绝首次编辑）也已修。
> 如果你的网关**确实拒绝新增 beta 头**且尚未升级到 2.1.348，可先设 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 绕过。

## ⭐⭐ 与你（Linux / NFS / 沙箱 / 内网）最相关的 8 条

| # | 修复 / 改进 |
|---|---|
| 1 | **Linux：修「`pkill -f` 会杀掉运行它的那条 Bash 命令，`pgrep -f` 会找到它自己的 shell」** |
| 2 | **Linux：修「`~/.claude.json` 可写但所在目录只读（如沙箱里）时不保存、首次设置反复重来」** |
| 3 | **修「沙箱命令后，符号链接的 `.git/hooks` 或设置文件被删」→ 现在会改名并告知你** —— NFS/软链 |
| 4 | **修「停止状态栏、钩子或 shell 命令时，偶尔终止了同 PID 的无关进程」（macOS/Linux）** |
| 5 | **修「自动更新插件时，把能用的插件换成 npm 包装不上的那个」** —— **内网 npm 不可达场景** |
| 6 | **改进「插件技能很多的会话启动时间」，慢盘最明显** —— NFS/慢盘 |
| 7 | **修「Fedora 未装 gettext 时，未识别命令不断起 shell 直到耗尽内存」** —— Linux 服务器 |
| 8 | **修「停止 `gh` 调用时把 GitHub CLI（gh 2.103+）登出」**；若 Linux 上开了 `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`，需 `gh` 2.104+ |

## ⚠️ 行为变更

| # | 变更 |
|---|---|
| 1 | **`MEMORY.md` 不再作为「必须遵守的指令」呈现给 Claude**；严格规则放 `CLAUDE.md` |
| 2 | **`claude -p` / VS Code 在计划会话要继续到 Console API key 的账户前会停止**；VS Code 用 `/fork`，`-p` 用 `--fork-session` 或 `--allow-account-switch` |
| 3 | **`claude -p` 与管道运行**：技能/命令里带管道参数的 `!` shell 行（超过一个单词）留给 Claude 执行 |
| 4 | **`/code-review` 在 Opus 5.5 / Fable（低于 max effort）只找漏掉的 bug 并隐藏次要发现**；`--include-nits` / `--include-pre-existing` 显示 |
| 5 | **OTel 成本/token/请求数据在登录 Claude 时会带出第三方插件与其技能名**；要隐藏设 `OTEL_LOG_TOOL_DETAILS=0` |
| 6 | **在挂载 `.credentials.json` 的容器里退出登录会同时登出宿主机并清除其插件密钥** |
| 7 | **沙箱/云/Remote Control 会话的 diff 视图对仓库 git 过滤器会改动的文件显示无内容**（如 `nbstripout` 下的笔记本） |
| 8 | **Artifact 工具发布上限提到 23 MiB**（页面/文本原 16 MiB、其余 15 MiB） |

## 一、其他重要修复

- 修「你停止的后台命令、agent、monitor、MCP 调用在 App 重启或重开会话后被重启」
- 修「用量上限消息在后台命令/定时任务/队友每唤醒一次 Claude 就重复一次」
- 修「`/compact` 或 `!` 命令期间输入的消息被拆成多条轮次发送」
- 修「2.1.341~346 启动的会话里，你让它记住的密码/验证码被自动记忆移除」
- 修「auto 模式阻断你刚在终端/VS Code/Desktop 批准的计划步骤」
- 修「auto 模式把不删任何东西的 Bash 命令当危险删除拒绝」
- 修「被告知只在后台子代理完成后继续时，Claude 无限等待」
- 修「慢 commit/push 被移到后台时，失败的 commit 钩子可能抹掉 Claude 接下来的编辑」
- 修「刚压缩就恢复的会话覆盖较早的文件备份，导致回滚代码恢复错文本」
- 修「云/remote-control 会话里回到 `/compact` 之前的回滚在重启后失效」
- 修「Claude 能覆盖它没读过的笔记本，或在旧模型上覆盖你停止它读取的文件」
- 修「会话重命名/自动标题有时变回旧名；后台会话首轮后被重命名」
- 修「慢连接/繁忙容器里鼠标移动打断 Claude，或在提示框里输入 `35;61;29M` 这类文本」
- 修「高表格在流式输出时列宽变化导致回滚区文本丢失或重复」
- 修「撤销（`Ctrl+_`）把粘贴/补全/历史选择连同输入一起去掉」
- 修「`↑` 后被对话框或 `Ctrl+O` 打断时丢失写了一半的提示；`↑` 唤回被停的提示却不带图」
- 修「停放的 `!`/`/` 命令自己跑回来，并随下一行输入一起执行」
- 修「粘贴图片后换行时提示里多一个空格」
- 修「插件市场更新会删掉市场目录里你自己未推送的改动」→ 现在进 `~/.claude/plugins/.trash`
- 修「`git-subdir` 插件的私有仓库在 macOS 上因钥匙串里的 HTTPS 登录而装不上」
- 修「`~/.claude` 里自定义 agent/命令/输出风格在重载超过 3 秒时从运行中会话消失」
- 修「`/branch` 或把会话复制到别的账户后，Claude 给较早子代理发消息报 "No transcript found"」
- 修「部分工作流立即报 `parallel() expects an array of functions, not promises`」
- 修「`/cd` 后子代理拿不到新目录的 `CLAUDE.md`」
- 修「`.bash_profile` 切换目录时，Bash 命令偶尔跑错目录」
- 修「连接器有时没有工具（服务器拒收 setup 消息）」
- 修「同名地址的插件 MCP 服务器把未登录的 claude.ai 连接器在交互会话里藏起来」
- 修「MCP 表单：登录/重连后被取消、第一个在服务器取消后仍开着、HTTP 工具调用在表单开着时 60 秒超时」
- 修「带日期的模型 ID（如 `claude-haiku-4-5-20251001`）在 Foundry 上用默认部署名失败」
- 修「`anthropic-user-profile-id` 自定义头在 Bedrock 上无效」（ID 改为进请求体）
- 修「`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` 不限制单条回复的并发工具调用」
- 修「Read 工具对很多无 BOM 的 UTF-16 文件显示乱码」
- 修「`/permissions` 与 `/config` 写不进设置文件却提示已修改」
- 修「`claude purge` 静默留下项目外的 git worktree transcript」→ 现在会警告
- 修「macOS 27 上 Claude in Chrome 设置一直等待」
- 修「屏幕阅读器模式下回复里的链接不显示地址」

## 二、新增

| 项 | 说明 |
|---|---|
| **`UserPromptSubmit` 钩子新增 `attachments` 输入** | 随提示发送的图片与文档（每张图片带文件路径） |
| **全屏选择/打开链接的按键** | 空提示处 `Shift+Left` 显示光标；`Ctrl+]` 打开光标下的链接 |
| **`CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`** | 设置后 `claude -p` 会从最新完好备份恢复损坏的 `~/.claude.json`，而不是退出 |
| **`claude -p` 的 stderr 警告** | 托管钩子无法运行/超时/返回非法 JSON 时会警告 |
| **屏幕阅读器模式下权限提示新增 note 字段** | 选中选项后按 Tab |
| **Windows：Git Bash 直接输入 `rm` 家目录会被拒**（脚本、`bash -c`、PowerShell 不拦） | |

## 三、其他改进

- **改进**：auto 模式拦截后的提示 —— 带管道或 `&&` 的命令现在可对**会话**允许，而不只是单次
- **改进**：`claude -p` 与 `dontAsk` 模式下，权限规则允许程序但不通过 `xargs` 时，Claude 直接运行该程序而非放弃
- **改进**：灰色文本与浅色主题下彩色词的对比度
- **改进**：Remote Control/云会话显示分支落后多少、PR 有没有新提交
- **改进**：Windows 某些慢 PC 上 Git Bash 启动超 10 秒时的 Bash 速度；那里的 `ssh` 现在需要 SSH agent
- **VSCode**：约 10 项修复（权限提示误答、Python 环境选择、映射盘编辑丢失、新外观气泡等）
- **远程控制/云端**：多项修复

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.348（原生二进制，**300.3 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `4b9d91c4…5257` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = 4b9d91c439fe61367d06c797a894a59838b82b8b381425660361cf04cfcc5257
            size   = 314,901,248 bytes
```

> **下载方式**：从国内镜像下载（首次成功），再**按官方 manifest 逐字节校验通过**，并随包附带官方 `manifest.json`（2,101 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.348-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.348-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.348 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 300MB（符号链接，但离线包不能删）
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
- **网关拒收新增 beta 头（403）**：`"CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"`；本版已修「403 命名该头导致每条消息失败」的回归。
- 首次响应等待固定 5 分钟；要更久提高 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS"`。
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 网关改写 API 错误导致卡住时：加 `"CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE": "1"`。
- **2.1.345 起 `sandbox.autoAllowBashIfSandboxed` 不再自动放行沙箱 Bash**，无人值守需用显式规则。

> **离线安装 ≠ 离线调用模型**。

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.348   # 二进制 300.3 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**307 MB**（含 5.9 MB 运行时）。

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
6. **若你正在用 2.1.347 且经网关访问 —— 请升级到本版**（4 个 2.1.347 回归已修）。

## 八、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.348-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.348-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.348-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
