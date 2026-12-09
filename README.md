# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.339` → `2.1.340`**（AOT 构建，**75 条改动**）
> 部署前请先看第一节的兼容性要求（2.1.339 引入的 AOT 变更，2.1.340 延续）。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.340-linux-x86_64.tar.gz` | 完整离线包（**148 MB**，解包后 293 MB） |
| `claude-offline-2.1.340-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = 2265a8949ff33239b04da72e2dedb0e7aabb04f9bbb80c3d6c4ed6df7d8c8ccf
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
| libstdc++ | 二进制**不依赖** | `readelf -d`：只需 librt/libc/ld-linux/libpthread/libdl/libm |
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError: Maximum call stack size exceeded`；540 → 通过（2.1.339/340 均复检） |
| 内存 | `--version` 峰值约 28 MB；`--help` 约 92 MB | `/usr/bin/time -v` |
| **`vm.overcommit_memory`** | **不能是 2** | 官方 changelog 警告；本机为 0，未实测 |

## 二、安全加固环境：比 2.1.337 及更早版本更友好 ✅

| 检查 | 结果 | 说明 |
|---|---|---|
| `GNU_STACK` | `RW` | **无需可执行栈**，SELinux/PaX 不拦 |
| `GNU_RELRO` | ✅ | 部分 RELRO |
| JIT（W^X） | **不需要** | AOT 去掉 JIT → 对强制 W^X 的加固内核更兼容 |
| `io_uring` | 未使用 | 不需要新内核特性 |

## 三、前后版本兼容（实测全部通过）✅

| 测试 | 结果 |
|---|---|
| 新版写 `~/.claude.json` → 旧版读（降级） | ✅ 正常 |
| 旧版写配置 → 新版读（升级） | ✅ 正常 |
| 两版本并存同一 `versions/` + 共用 runtime | ✅ 各自独立运行 |

安装器 `--force` 升级会先备份旧目录，历史版本 Release 也都在 GitHub 上，**可随时回滚**。

## 四、⚠️ 服务器部署的风险点

| # | 风险 | 触发条件 | 应对 |
|---|---|---|---|
| 1 | **NFS 家目录会变慢** | 程序在 NFS 上 | AOT 把代码拆成很多小 LOAD 段：本地盘更快（`--help` 87→32 ms），走网络每次 mmap 都慢（9p 上 `--version` 34→221 ms，6.5×）。**建议装到本地盘**，用 `--link` 指向 |
| 2 | **栈限制** | `ulimit -s` < 540 KB | 部署前检查；必要时 `ulimit -s 8192` |
| 3 | **`vm.overcommit_memory=2`** | K8s / 部分云镜像 | 部署前 `sysctl vm.overcommit_memory`（应 0 或 1） |
| 4 | **无 JIT → 重计算变慢** | 插件做大量计算 | 官方明确承认；日常交互影响小 |

## 五、上线前自检（目标机同款环境）

```bash
ulimit -s                                    # 需 ≥ 540
cat /proc/sys/vm/overcommit_memory            # 应为 0 或 1
uname -r                                      # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1      # 应输出 sse4_1

# 不安装也能自检二进制
./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.340-linux-x64 --version
# 期望: 2.1.340 (Claude Code)
```

---

# 第二部分：更新说明（2.1.339 → 2.1.340，75 条）

## ⭐ 与你（NFS / 关遥测 / 内网）最相关

| # | 变更 |
|---|---|
| 1 | **修「git 无响应时 Claude Code 挂住」**（退出、恢复会话、用 worktree 时）—— **NFS 直接命中** |
| 2 | **修「关闭遥测时，API 错误后长时间没有任何画面」** —— 你的配置 |
| 3 | **修「`~/.claude.json` 含非法值时 Claude Code 崩溃」** |
| 4 | **修「`NODE_OPTIONS` 含 `--inspect` 时无法启动」** |
| 5 | **修「2.1.339 的回归：某些插件被更新关掉」** |
| 6 | **修「被杀的 `grep`/`diff` 被报成 "No matches found"/"Files differ"」** |
| 7 | **修「`pkill`/`kill` 命令有时让桌面 App 崩溃或结束自己的会话」** |
| 8 | 修「`claude respawn --all` 重复执行已运行过的 shell 命令」 |

## ⚠️ 行为变更

| # | 变更 |
|---|---|
| 1 | **accept edits 模式下每个 `mv` 都会先询问**；headless/后台/定时任务在该模式下需要 allow 规则（如 `Bash(mv *)`） |
| 2 | **auto 模式会阻断 MCP 服务器发起的浏览器/模拟器动作**（如 Playwright 点击），即使有规则允许 |
| 3 | **Team/Enterprise 登录过期时通常直接停止**，不再继续用保存的 Console 登录 |
| 4 | **项目/插件来的 skills、commands、agents，其 frontmatter 超过 64 KB 将不加载**（`/status` 会指出文件） |
| 5 | 第三方市场插件的编辑，多数情况要等新版本或重装才生效 |
| 6 | 插件下载在 git 无法应用 `insteadOf` 地址改写时会失败 |
| 7 | macOS 15+ 的 computer use 改为**后台工作**（可继续用 Mac）；`/config` 可切回 |
| 8 | Windows：Bash 命令的反斜杠处理改为与 Git Bash 一致（含连续两个反斜杠的命令需检查） |

## 一、新增（企业 / 网关）

- 托管设置新增 **`lockedEffortLevel`**（管理员可锁定组织的 effort 档位）
- Enterprise Admin Console 托管的 Vertex 组织：**`/login` 支持 Google 登录**（替代自己的 gcloud 凭据）
- **网关：`managed.require_loaded_settings`** —— 拒绝尚未加载组织设置的人发来的请求
- **网关：审计事件新增登录、每个请求的 IP 与 User-Agent**
- 网关启动警告：4 个 Claude Desktop 将于 **2026-12-17** 停止接受的设置（如 `chatTabEnabled`）

## 二、其他修复

- 修「Apple silicon 上 Intel (x64) Linux 容器里崩溃」
- 修「Claude Code 在回复中途被杀后，恢复的对话偶尔丢消息」
- 修「快速连按两次粘贴导致文本丢失，以及部分非英文字符乱码」 —— **中文输入相关**
- 修「启动时输入的文本被当成 Remote Control 提问的回答」
- 修「Code Mode 有时在你回答前就关掉提问/权限提示」
- 修「Code Mode 读/写文件超 20 秒就停止」→ 现在最多等 5 分钟
- 修「auto 模式拒绝了你某个钩子改过的动作」
- 修「MCP 工具在远端服务器回复慢后一直不可用、坏回复后调用挂住、多图结果被截断」
- 修「`localhost` 上的 HTTP 钩子在部分机器被拒」
- 修「artifact 在 `/clear`、回滚、fork 后无法发布」
- 修「`/logout` 在 Enterprise Admin Console 托管的 Bedrock/Vertex/Foundry 上不可用」
- 修「托管设置里 `maxEffortLevel` 或 `forceLoginMethod` 写错被静默忽略」
- 改进「超大文件中小改动的 diff 速度」
- Windows：每会话内存**降低约 1/4**；钩子在 Bedrock/Vertex/Foundry 上启动更快

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.340（原生二进制，**283.0 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `cbb5466c…c5b4` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = cbb5466c580f0d0dbff671571eba215867736d43af8e7b894446fd4393aac5b4
            size   = 296,764,264 bytes
```

> **下载方式**：国内镜像获取（首次成功），再**按官方 manifest 逐字节校验通过**，
> 并随包附带官方 `manifest.json`（2,101 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.340-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.340-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.340 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 283MB（符号链接，但离线包不能删）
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

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.340   # 二进制 283.0 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**289 MB**（含 5.9 MB 运行时）。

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
split -b 90M -d claude-offline-2.1.340-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.340-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.340-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
