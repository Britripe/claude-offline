# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.337` → `2.1.339`**
> ⚠️ **本版二进制改为 AOT 预编译**，体积从 428 MB 降到 295 MB，并**新增两条运行要求** —— 部署前请务必看第二节。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.339-linux-x86_64.tar.gz` | 完整离线包（**147 MB**，解包后 291 MB） |
| `claude-offline-2.1.339-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = d60b75204f98ead6d71040c1976d09b87aa180082992759b8cb96c08eace9f82
```

---

# 第一部分：⚠️ 兼容性与环境要求（部署前必读）

> 测试环境：WSL2 内核 6.18.58 x86_64；`ulimit -s` 8192 KB；`vm.overcommit_memory=0`

## 一、硬性要求（逐项实测）

| 项 | 要求 | 依据 / 实测 |
|---|---|---|
| 架构 | **x86-64** | ELF `Machine: x86-64` |
| **CPU 指令集** | **SSE4.1 及以上**（Penryn/Nehalem，2008+）；**不需要 AVX/AVX2** | 反汇编采样：旧版 SSE4.1×72；新版 SSE4.1×39、SSE4.2×3、**ymm(AVX)=0** |
| **内核** | **≥ 3.2.0** | ELF ABI tag 明确写 `ABI: 3.2.0` |
| glibc | 最高只需 `GLIBC_2.26`（随身运行时 2.31 足够） | `readelf -V`，新旧版需求完全相同 |
| libstdc++ | 二进制**不依赖**（NEEDED 里没有） | `readelf -d`：只需 librt/libc/ld-linux/libpthread/libdl/libm |
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError: Maximum call stack size exceeded`；540 → 通过 |
| 内存 | `--version` 峰值 **28 MB**；`--help` 峰值 **92 MB** | `/usr/bin/time -v` |
| **`vm.overcommit_memory`** | **不能是 2** | 官方 changelog 警告；本机为 0，**未实测** |
| `ulimit -d` | 官方称 < 7 GB 可能失败 | 本机测 1/3/6/8 GB **全通过，未复现** |

## 二、安全加固环境：比旧版更友好 ✅

| 检查 | 旧版 2.1.337 | 新版 2.1.339 | 说明 |
|---|---|---|---|
| `GNU_STACK` | `RW` | `RW` | **无需可执行栈**，SELinux/PaX 不拦 |
| `GNU_RELRO` | ✅ | ✅ | 部分 RELRO |
| **JIT（W^X）** | 需要 | **不再需要** | AOT 去掉 JIT → **对强制 W^X 的加固内核更兼容** |
| `io_uring` | 未用 | **未用** | 不需要新内核特性 |

## 三、前后版本兼容（实测全部通过）✅

| 测试 | 结果 |
|---|---|
| 2.1.339 写 `~/.claude.json` → 2.1.337 读（**降级**） | ✅ `--version`、`-p` 均正常 |
| 2.1.337 写配置 → 2.1.339 读（**升级**） | ✅ 正常 |
| 两版本并存同一 `versions/` + 共用 runtime | ✅ 各自独立运行 |

配置键（`firstStartTime` / `firstStartVersion` / `machineID` / `migrationVersion` / `pluginUsage` / `seenNotifications` / `userID`）两版互通，**可放心升级或回滚**。
安装器 `--force` 升级会先备份旧目录，且 2.1.337 的 Release 仍在 GitHub 上。

## 四、⚠️ 服务器部署的 4 个真实风险点

| # | 风险 | 触发条件 | 应对 |
|---|---|---|---|
| 1 | **NFS 家目录会变慢** | `~/.local/share/claude` 在 NFS 上 | AOT 把代码拆成很多**小 LOAD 段**：本地盘无感（`--help` 87→**32 ms**，更快），但走网络每次 mmap 都慢（9p 上 `--version` 34→**221 ms，6.5×**）。**建议装到本地盘**（如 `/opt/claude`），用 `--link` 或软链指向 |
| 2 | **栈限制** | 目标机 `ulimit -s` < 540 KB | 部署前检查 `ulimit -s` |
| 3 | **`vm.overcommit_memory=2`** | K8s / 部分云镜像默认设 2 | 部署前 `sysctl vm.overcommit_memory`（应为 0 或 1） |
| 4 | **无 JIT → 重计算变慢** | 插件做大量计算 | 官方明确承认；日常交互影响很小 |

## 五、上线前建议的 3 步验证（目标机同款环境）

```bash
# 1) 环境体检
ulimit -s                                        # 需 ≥ 540（单位 KB）
cat /proc/sys/vm/overcommit_memory                # 应为 0 或 1
uname -r                                          # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1          # 应输出 sse4_1

# 2) 二进制自检（解包后，不安装）
./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.339-linux-x64 --version
# 期望: 2.1.339 (Claude Code)

# 3) 装完跑一次
claude -p 'hi'    # 未配端点时报 "Not logged in" 属正常，说明解释器完整可用
```

---

# 第二部分：为什么小 133.6 MB（AOT 变更详解）

**不是删功能，是换编译方式**。官方 changelog：`Changed the binaries for every platform to be compiled ahead of time`。

| Section | 2.1.337 | 2.1.339 | 差 | 原因 |
|---|---|---|---|---|
| `.bun` | 255.5 MB | 208.2 MB | **−47.3 MB** | 内嵌 **JS 源码 → 字节码** |
| `.text` | 137.2 MB | ~61.3 MB | **−75 MB** | **JIT 编译器被移除** |
| `.rodata` | 30.1 MB | ~20.8 MB | −9 MB | 随源码缩减 |
| **合计** | **428.3** | **294.7** | **−133.6** | |

**最硬证据**：二进制里可读的 `function ` 字符串从 **103,265 处降到 4,292 处（−96%）** —— 源码文本被字节码取代。

**性能权衡**（本地 ext4 实测）：

| 场景 | 2.1.337 | 2.1.339 |
|---|---|---|
| `--help` 启动 | 87 ms | **32 ms（快 2.7×）** |
| `--version` 启动 | 7 ms | 6 ms |
| `--help` 内存峰值 | 110 MB | **92 MB（省 16%）** |
| 插件重计算 | 快（JIT） | **慢（无 JIT）** |

---

# 第三部分：更新说明（2.1.337 → 2.1.339，123 条）

## ⭐ 与你（NFS / 关遥测 / 网关 / 中文输入）最相关

| # | 变更 |
|---|---|
| 1 | **修「Windows：`.claude.json` 在云盘上仅在线时被替换为默认设置」**（同类问题在 Linux 网络盘也可能发生） |
| 2 | **修「编辑混用 CRLF/LF 的文件时 Edit 重写所有行尾」** —— 在 Windows 编辑过的文件传到 Linux 会被整片改写 |
| 3 | **改进「文件极多的目录（如家目录）的内存占用」** |
| 4 | **修「权限提示处输入的中文/日文/韩文粘贴、听写或键入会丢失」** → 现在会进入你的消息 |
| 5 | 新增「强制结束 auto 模式内置安全检查」的警告（经网关连接的用户会看到） |
| 6 | 修「`EDIT` 外部编辑器在 `$EDITOR`/`$VISUAL` 含引号时打不开」 |
| 7 | 修「`~` 在某些 `=` 形式参数里不展开」（如 `--settings=~/settings.json`） |
| 8 | 修「数字型环境变量丢单位：`64k` 现在等于 64000」 |
| 9 | 修「`CLAUDE.md` 的 Markdown 导入在其后跟逗号/句号时不加载」；`@agent-name` 后跟句号时被忽略 |
| 10 | 修「`-p` 在 Vertex/Foundry 上服务器错误截断响应时不再重试」→ 现在按重试上限重试 |

## ⚠️ 行为变更

| # | 变更 |
|---|---|
| 1 | **权限提示与提问会等你处理未发送的消息**（发送 / 清空 / Ctrl+S 暂存后才能回答） |
| 2 | **Remote Control 默认开启前会先在终端询问**；管理员可用 `remoteControlAtStartup` 强制 |
| 3 | `disableRemoteControl` 的读取方式变更 |
| 4 | auto 模式在**更多情况改为询问**（而非直接拒绝），包括沙箱命令尝试访问的新主机 |
| 5 | 启动时关于组织托管设置的提问**默认落在「No, exit」** |
| 6 | 会话在**换账号/组织**继续前会提示（可退出、换登录或复制会话继续） |
| 7 | **移除** auto 模式首次读取工作目录外文件的一次性询问（`permissions.blockReadsOutsideWorkingDirectories` 仍会拦） |
| 8 | 移除问题里的选项预览与「Chat about this」行 |
| 9 | macOS：computer use 要求 **macOS 14+** |
| 10 | 插件本地市场安装的编辑在 default/accept-edits 模式下先询问 |

## 一、稳定性 / 数据安全

- 修「worktree 在刚保存工作、有工作流在跑或会话在其中启动时仍被删除」
- 修「回复只显示一半时连接断开、Claude 无法完成，导致已显示部分消失」
- 修「暂停或恢复会话后首条消息偶尔发两次并重复计费」
- 修「`/btw` 之后下一条消息重新为整个对话付费」→ 现在遵循 `promptCacheTtl`
- 修「周期定时任务在恢复/重启后跳过一次，以及 `*/11`、`*/55` 分钟计划多发」
- 修「加密 Linux 家目录且项目路径很长时对话不保存」
- 修「Ctrl+C/Ctrl+D 在权限提示、MCP 表单、`claude setup-token` 中无效」→ 按两次可取消或退出
- 修「慢连接把多行粘贴打断成逐行发送」
- 修「关闭遥测时终端标题缺失」→ `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` 可停掉这些请求
- 修「全屏中滚轮滚动指针未悬停的列表/面板」
- 修「Ctrl+B 在命令前几秒不生效」
- 修「VS Code/JetBrains 终端全屏时 Linux 上中键粘贴两次」

## 二、其他修复（摘要）

- 修「`/add-dir`、`/cd`、`/export` 不接受带引号或拖入的路径」
- 修「MCP prompt 命令拆分引号参数」；Claude 看不到失败 MCP 工具结果里的图片
- 修「`/code-review` 因某个标签过长而显示 `Invalid tool parameters`」
- 修「Stop 钩子在回合无文本结束时拿到上一轮的回复」
- 修「`claude --bg` 在 Windows 上 stdin 是无人连接的命名管道时崩溃」
- 修「artifact 更新在同时发送其他文件时被拒」
- 修「添加到 `/model`：Bedrock/Vertex/Foundry 上的 Haiku 5.5」
- VSCode：新安装默认启用 new look；新增 Find、建议任务、MCP 表单等约 40 条改进

## 三、注意事项

1. **npm `latest` 仍是 2.1.337，2.1.339 在 `next` 标签**（官方 CDN `latest` 已指向 2.1.339）。若你要求只跟随 npm stable，可暂缓。
2. 官方**回滚了 2.1.337 的一个修复**（云会话用量上限时的重复请求），原因是可能导致 Claude 在你按 Stop 后重新开始。
3. 2.1.338 不存在（跳过）。
4. 自托管 runner 有**破坏性变更**（本包不涉及）。

---

# 第四部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.339（原生二进制，**281.1 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `d75a18d2…4bfe` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = d75a18d2410ad9e4975803acf90135def745fa25a676baf84387265e82254bfe
            size   = 294,691,688 bytes
```

> **下载方式**：国内镜像获取（首次成功），再**按官方 manifest 逐字节校验通过**，
> 并随包附带官方 `manifest.json`（2,101 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.339-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.339-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.339 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 281MB（符号链接，但离线包不能删）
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
~/.local/share/claude/versions/2.1.339   # 二进制 281.1 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**287 MB**（含 5.9 MB 运行时）。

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
split -b 90M -d claude-offline-2.1.339-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.339-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.339-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
