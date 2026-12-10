# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.341` → `2.1.345`**（AOT 构建，**105 条改动**；342/343/344 无独立 changelog）
> 部署前请先看第一节的兼容性要求，以及第二节的**三条破坏性行为变更**。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.345-linux-x86_64.tar.gz` | 完整离线包（**151 MB**，解包后 300 MB） |
| `claude-offline-2.1.345-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = fc7eaa5964b9020b7c47904fc0406515ddcab3fdcf9d3da9291af2886a29694d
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
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError`；540 → 通过（339/340/341/345 均复检） |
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
  ./claude-offline/claude-code/claude-2.1.345-linux-x64 --version
# 期望: 2.1.345 (Claude Code)
```

---

# 第二部分：更新说明（2.1.341 → 2.1.345，105 条）

## ⛔ 三条会破坏现有配置的行为变更（务必先看）

| # | 变更 | 影响 |
|---|---|---|
| 1 | **auto 模式现在与普通命令一样检查沙箱化 Bash**：`sandbox.autoAllowBashIfSandboxed` **不再自动放行**；对 `Bash` 整体的 ask 规则也会对沙箱命令生效 | **如果你的无人值守流程依赖"沙箱内免提示"，升级后会开始被询问/拒绝** |
| 2 | **auto 模式忽略来自「技能/命令/agent」hooks 的批准**（只有设置里与插件里的 hooks 仍可批准） | 靠 skill 内 hook 自动批准的流程会失效 |
| 3 | **托管的 `sandbox` 设置有非法值时不再被静默忽略**（可限制命令甚至阻止启动）；`claude doctor` 会列出大部分此类值 | 升级后可能启动失败，**需先检查托管 sandbox 配置** |

## ⭐⭐ 与你（网关 / NFS / MCP / 压缩）最相关的 8 条

| # | 修复 |
|---|---|
| 1 | **修「MCP 工具太大导致单次请求放不下时，对话一直卡在 `Prompt is too long`」** |
| 2 | **修「经 `ANTHROPIC_BASE_URL` 网关恢复的会话会切到另一个模型 ID，导致下一条消息失败」** —— **直接命中你的网关** |
| 3 | **修「`git status` 慢的仓库里，并行子代理的 Bash 命令会等几分钟」** —— NFS |
| 4 | **修「Linux 上沙箱命令起不来」**（当不可写的目录位于不可读的目录之内时） |
| 5 | **修「`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` 在 Linux 上导致 Bash 不加载 `~/.profile`」** |
| 6 | **修「一次编辑超大文件的会话里，每次提示都高内存」** |
| 7 | **改进「经 `ANTHROPIC_BASE_URL` 代理时的成本：子代理状态行用大幅更少的 token」** |
| 8 | **修「订正 MCP 服务器设置后仍被跳过最多 15 分钟」**；本地 MCP 长调用在电脑从睡眠唤醒后超时 |

## 一、其他重要修复

- 修「Mac/Linux 上停止本地 MCP 服务器时**误杀无关程序**」
- 修「插件重命名后市场读不到导致插件被卸载」；市场更新带来坏 `marketplace.json` 后插件不再加载
- 修「`claude plugin install` 在从未打开过 Claude Code 的机器上对官方插件失败」
- 修「Bitbucket 从 bitbucket.org 迁到 ssh.bitbucket.org 后，SSH 拉取插件市场失败」
- 修「`/model` 在 Bedrock/Vertex/Foundry 上把你留在账号不可用的模型上」
- 修「`/model` 对已保存模型的 Enterprise 成员显示/运行错误的默认模型」
- 修「rewind 在 Claude 的编辑被拒后覆盖了你自己对文件的修改」
- 修「API 拒绝某个图片/文档时，内容被无提示地从对话移除」→ 现在会告知
- 修「后台 hooks 静默失败」→ 现在可见；`async` 钩子以退出码 2 结束的消息会传给 Claude
- 修「`/cd` 之后项目设置里的 hooks 拿到错误的 `$CLAUDE_PROJECT_DIR`」
- 修「`~/.claude/rules` 里含 Claude Code 读不了的链接时规则被忽略」
- 修「worktree 会话与子代理拒绝普通 Bash 命令（如循环、`source`）」
- 修「定时任务里的子代理拿到整个任务并可能全做一遍」
- 修「子代理工作树在后台工作结束后仍被锁，或在子代理完成时来消息就被删」
- 修「rewind/retry/编辑消息后，Claude 还在等已经结束的后台 agent」
- 修「`/stop` 在 `claude agents` 里输入会新开会话」
- 修「长后台会话在重启后首轮卡住」
- 修「`/code-review` 在分支未检出时每次读取都问权限」
- 修「用 Write/Edit 刚保存的技能被调用时报 `Unknown skill`」
- 修「auto 模式把普通操作误判为绕过 Claude Code 自己关掉的工具（如 Windows 上的 PowerShell）」
- 修「关闭 auto-memory 后，打开中的对话仍在存记忆」
- 修「`claude purge` 在 `~/.claude/projects` 或其项目文件夹是符号链接时**报成功却留下数据**」→ 现在退出码 1 并列出需手工删除项
- 修「小/窄窗口里问题的选中项、`/model`、MCP 的 "don't ask again"、`/config` 长设置名被隐藏」
- 修「全屏选择时滚动导致复制文本重复或乱序」
- 修「在家目录启动 Claude Code 时 macOS 无理由询问文件夹访问」
- 修「`/voice on` 被当作未知模式拒绝」
- 修「OTel 的活跃时间把电脑睡眠时间算进去」
- 修「云/Remote Control 会话有时永远等权限提示、忽略模型切换、覆盖你选的权限模式」

## 二、新增

| 项 | 说明 |
|---|---|
| **`/workflows` 里按 `p` 恢复失败/停止的工作流** | 已完成的 agent 不会重跑 |
| **Workforce Identity（Vertex）/ Microsoft Entra ID（Foundry）登录** | 用于 Enterprise Admin Console 托管的组织，替代 gcloud/az |
| **`permissions.webFetchAllowRulesSkipAsk`**（托管） | 允许的站点即使有"其它全问"的规则也免询问 |
| **`sandbox.allowManagedExcludedCommandsOnly`**（托管） | 只有管理员能把命令排除出沙箱 |
| **hooks 新增 `model` 与 `context_window.context_window_size`** | 工具/权限/Stop 钩子可见 |
| **OTel 新增 `canonical_model`、每次请求的成本与上下文窗口、插件未加载事件** | |
| **全屏 Shift+点击选文本** | 点击起点，Shift+点击终点 |
| **`/changelog`**（原 `/release-notes`） | 显示自上次更新以来的变化，可搜索 |
| 自动会话标题改进 | 现在会点出工作目标 |

## 三、行为变更（其余）

- **计划模式**：Claude 自己决定是否用 Explore/Plan agent；只在方法不明确时建议计划模式
- **Claude 提问后**：同一回复里其他计划动作不再执行，Claude 带着你的回答重新决定
- **auto memory**：可以再次依据"你让它记住的放行"（如"commit 后总是 push"）执行而不每次询问
- **`claude login` / `claude logout`** 现在指向 `claude auth login` / `claude auth logout`，不再启动会话
- **macOS 托管偏好设置**：`Settings` 下的 `cleanupPeriodDays`/`desktopSessionCleanupPeriodDays` 再次被忽略（同 2.1.341 前），请放到 `Settings` 外
- **沙箱**改为在 PATH 上找 `@anthropic-ai/sandbox-runtime`；若 Java 工具失去网络，用 `--prefix ~/.npm-global` 重装
- **macOS computer use**：输入新提示后，可在 24 小时内使用你允许过的 App
- **Workforce Identity 管理员**：让大家更新前，先把以 `/gateway-sign-in/callback` 结尾的跳转地址注册到 IdP，否则无法登录
- Windows：`claude purge` 在少数场景（如 `~/.claude` 链到网络共享）改为退出码 1 并列出需手工删除项
- 自托管 runner 有多项破坏性变更（本包不涉及）

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.345（原生二进制，**289.9 MB**，AOT 预编译） | **官方 CDN** 产物，sha256 `ae700e8e…39d6` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = ae700e8ead0ca546017716bb07d708b13647de63e0cb9218eed14f3ec59139d6
            size   = 303,960,936 bytes
```

> **下载方式**：本次 **npm 镜像未同步 2.1.345**（HTTP 404），改从**官方 CDN** 直取（断点续传），
> 再按官方 manifest 逐字节校验通过；随包附带官方 `manifest.json`（2,101 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.345-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.345-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.345 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 290MB（符号链接，但离线包不能删）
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
- **本版起 `sandbox.autoAllowBashIfSandboxed` 不再自动放行沙箱 Bash**，无人值守流程需改用显式允许规则。

> **离线安装 ≠ 离线调用模型**。

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.345   # 二进制 289.9 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**296 MB**（含 5.9 MB 运行时）。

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
6. **升级前先检查托管 `sandbox` 设置是否有非法值**（本版起不再静默忽略）。

## 八、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.345-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.345-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.345-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
