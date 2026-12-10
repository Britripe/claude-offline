# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.340` → `2.1.341`**（AOT 构建，**90 条改动**）
> 部署前请先看第一节的兼容性要求。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.341-linux-x86_64.tar.gz` | 完整离线包（**149 MB**，解包后 296 MB） |
| `claude-offline-2.1.341-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = 9ba675b696006fdc353663e1511398d4a8683b16853c05be473ed2cd1622665e
```

---

# 第一部分：兼容性与环境要求（部署前必读）

## 一、硬性要求（逐项实测）

| 项 | 要求 | 依据 / 实测 |
|---|---|---|
| 架构 | **x86-64** | ELF `Machine: x86-64` |
| **CPU 指令集** | **SSE4.1 及以上**（Penryn/Nehalem，2008+）；**不需要 AVX/AVX2** | 反汇编采样 |
| **内核** | **≥ 3.2.0** | ELF ABI tag `ABI: 3.2.0` |
| glibc | 最高只需 `GLIBC_2.26`（随身运行时 2.31 足够） | `readelf -V` |
| libstdc++ | 二进制**不依赖** | `readelf -d` |
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError: Maximum call stack size exceeded`；540 → 通过（339/340/341 均复检） |
| 内存 | `--version` 峰值约 28 MB；`--help` 约 92 MB | `/usr/bin/time -v` |
| **`vm.overcommit_memory`** | **不能是 2** | 官方 changelog；本机为 0，未实测 |

## 二、安全加固环境：比 2.1.337 及更早更友好 ✅

`GNU_STACK=RW`（无需可执行栈）、有 `GNU_RELRO`、**AOT 去掉 JIT 故不需要 W^X**、未使用 `io_uring`。

## 三、前后版本兼容（实测全部通过）✅

新版写配置 → 旧版读（降级）✅；旧版写配置 → 新版读（升级）✅；两版本并存共用 runtime ✅。
安装器 `--force` 会先备份旧目录，历史 Release 都在 GitHub 上，**可随时回滚**。

## 四、⚠️ 服务器部署的风险点

| # | 风险 | 应对 |
|---|---|---|
| 1 | **NFS 家目录会变慢** | AOT 把小代码段拆散：本地盘更快（`--help` 87→32 ms），网络盘明显变慢（9p 上 `--version` 34→221 ms）。**建议装到本地盘**，用 `--link` 指向 |
| 2 | **栈限制** | 部署前查 `ulimit -s`，必要时 `ulimit -s 8192` |
| 3 | **`vm.overcommit_memory=2`** | 部署前 `sysctl vm.overcommit_memory`（应 0 或 1） |
| 4 | **无 JIT → 重计算变慢** | 插件大量计算时明显；日常交互影响小 |

## 五、上线前自检

```bash
ulimit -s                                    # 需 ≥ 540
cat /proc/sys/vm/overcommit_memory            # 应为 0 或 1
uname -r                                      # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1      # 应输出 sse4_1

# 不安装也能自检二进制
./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.341-linux-x64 --version
# 期望: 2.1.341 (Claude Code)
```

---

# 第二部分：更新说明（2.1.340 → 2.1.341，90 条）

## ⭐⭐ 与你（内网网关 / 关遥测 / 压缩 / NFS）最相关

| # | 变更 |
|---|---|
| 1 | **新增 `customHeadersHelper`** —— 用一个命令为模型请求动态添加 HTTP 头，**专为需要短期令牌的网关设计** |
| 2 | **修「设置 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK` 时，claude.ai 账号的插件与技能不同步」** —— 关遥测场景 |
| 3 | **修「含大量大图片的对话压缩失败」**，以及**读很多大文件后整轮报 `Autocompact is thrashing`** —— 压缩 |
| 4 | **改进压缩速度**：`/compact`、自动压缩、`/rewind` **直接写摘要，不再先写草稿** |
| 5 | **修「一轮内反复编辑大文件时内存涨 1 GB 以上」**（Desktop / VS Code / `-p`） |
| 6 | **修「`claude doctor`、`claude update`、`/status`、插件安装在 npm 或 git 无响应时挂 10 分钟」** —— NFS/网络 |
| 7 | **修「`"defaultMode": "default"` 在托管/用户设置顶层时会话仍以 auto 模式启动」** → 现在按 manual |
| 8 | **修「2.1.340 起，凭据文件指向自建令牌服务时 Vertex 请求被拒」**（回归修复；如仍被拒设 `CLAUDE_CODE_GOOGLE_CREDENTIAL_HOSTS`） |

## ⚠️ 行为变更（需要留意）

| # | 变更 |
|---|---|
| 1 | **沙箱命令默认不再读取已保存的 SSH / 云凭据**；放行用 `sandbox.filesystem.allowRead`，或整体关闭用 `sandbox.credentials.preset: "none"` |
| 2 | **`claude -p` 在「继续另一个账号/API Key 的会话」前会停止**（分批上线）；`--allow-account-switch` 或 `CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` 可放行 |
| 3 | **demo 模式与后台会话会询问目录信任**；跳过可在 `~/.claude.json` 里设 `projects["<path>"].hasTrustDialogAccepted: true` |
| 4 | **使用未信任的其他仓库 worktree（如 submodule）前会询问** |
| 5 | **组织限制的 claude.ai 连接器**：没有单独设置的工具有**每次使用都询问** |
| 6 | **MCP 登录的本地回调端口改为可选**：提供商只接受一个端口时用 `--callback-port` |
| 7 | **对话框按键提示改为小写**（如 `enter to confirm`）—— 若有脚本匹配旧文本需更新 |
| 8 | **网关：`desktop` 设置被 Claude Desktop 移除时改为「带警告启动」**，而不是不启动 |
| 9 | **Windows：Bash 会拒绝那些被 `PreToolUse` 钩子把反斜杠加倍的命令** —— 自 2.1.340 起该钩子已不需要，且可能让 `rm` 删错文件，**建议移除** |
| 10 | **Windows：Bash 写入/移动/删除快捷方式（`.lnk`）与系统文件前会询问** |

## 一、稳定性 / 内存

- 修「远程 MCP 服务器在多会话并发使用后要求重新登录」；服务器提问的回答偶尔丢失
- 修「图片偶尔从对话中丢失」
- 修「定时任务偶尔在多会话同时运行，或重启后的后台会话不运行」
- 修「后台会话重启后偶尔重复首条提示或工具调用」
- 修「macOS 后台会话在你注销后丢失登录与网络」（下次开 `claude agents` 会重启）
- 修「大量图片或大文件导致 freeze / thrashing」（见上）
- 修「`FileChanged` 钩子监视数千文件变更时冻结」
- 修「展开超大 diff、导入含数千 MCP 服务器的设置时冻结」
- 修「终端在 `claude attach` 被杀后不可用；其他程序退出后键盘卡住」→ 按 Enter 可恢复
- 修「全屏模式有时复制不到选中文本、滚到底后不跟随新输出」
- 修「超长列表丢项、列表内表格显示为纯文本、印地语/孟加拉语文字在窗口右边缘被截断」

## 二、其他修复（摘要）

- 修「`claude -p` 在 `/compact` 这类内置命令失败时打印空行而不是错误」
- 修「`claude -p` 恢复的会话偶尔丢失较早消息，以及拒绝编辑未变更的文件」
- 修「`/model` 与 `/fast` 有时错报 fast 模式已开启」
- 修「Claude 有时撤销其他程序对 `settings.json` 的修改，并在警告前删掉拼错的权限规则」
- 修「MDM 与 `managed-settings.json` 规则在服务器设置为空时被忽略」
- 修「macOS 托管偏好设置里 `Settings` 键下的设置被忽略」
- 修「Bedrock 在需要代理的网络里、AWS profile 承担角色时失败」
- 修「`claude --teleport` 不接受会话链接」
- 改进「Linux 与 WSL：沙箱起不来时会说明原因」
- 改进「插件加载速度」（尤其 Windows）
- 改进「agents 视图：已完成的 agent 保持就绪从 1 小时到 4 小时」
- 改进「计划批准：选中 Yes 时开始输入会作为反馈发给 Claude」
- VSCode：约 13 条修复（含 >5 万字符粘贴现在支持到约 150 KB、网络共享顶层目录不再丢会话）

## 三、注意事项

- **npm `latest` 仍是 2.1.337**，2.1.339/340/341 都在 `next` 通道；官方 CDN `latest` 已指向 2.1.341
- 自托管 runner 有多项**破坏性变更**（本包不涉及）

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.341（原生二进制，**286.6 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `7ed57593…baaa` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = 7ed575937424744e244f16560d71438c1f4e77f3d1487b24d153d2750eb4baaa
            size   = 300,528,488 bytes
```

> **下载方式**：国内镜像获取（首次成功），再**按官方 manifest 逐字节校验通过**，
> 并随包附带官方 `manifest.json`（2,101 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.341-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.341-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.341 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 286MB（符号链接，但离线包不能删）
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

**本版新增：网关需要短期令牌时**，可用 `customHeadersHelper` 让 Claude Code 调用一个命令动态生成请求头：

```json
{
  "customHeadersHelper": "你的命令（输出 HTTP 头）"
}
```

其他常用项：
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`，
  或精确设定 `"CLAUDE_CODE_MAX_CONTEXT_TOKENS": "<数值>"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 网关改写 API 错误导致卡住时：加 `"CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE": "1"`。
- 若用沙箱且想免提示：加 `"sandbox": {"autoAllowBashIfSandboxed": true}`。
- 沙箱要读已保存的 SSH/云凭据：`sandbox.credentials.preset: "none"`（本版起默认**不读**）。
- 内网链路慢：可设 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS": "600000"`。

> **离线安装 ≠ 离线调用模型**。

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.341   # 二进制 286.6 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**293 MB**（含 5.9 MB 运行时）。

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
6. 若目标机 `ulimit -s` 偏小，可在 `~/.profile` 里加 `ulimit -s 8192` 再运行。

## 八、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.341-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.341-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.341-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
