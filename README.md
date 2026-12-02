# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.333` → `2.1.334`**（**283 条改动**）
> 本包只含 Claude Code 本体；模型配置直接写 `~/.claude/settings.json`（见第五节）

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.334-linux-x86_64.tar.gz` | 完整离线包（**187 MB**，解包后 407 MB） |
| `claude-offline-2.1.334-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含完整更新说明**） |

```
sha256 = a0a25b0ba8fa27fa13ce7a9b28da09bd60f0a729bddfd7e47da312146a1978a4
```

---

# 第一部分：更新说明（2.1.333 → 2.1.334）

## 改动规模

| 指标 | 数值 |
|---|---|
| 二进制 | 414,204,472 → **417,153,592 B**（+2.8 MB） |
| changelog | **286 行 / 283 条** |

## ⭐⭐⭐ 与你（网关 + 内网 mTLS + 关遥测）最相关的 8 条

| # | 变更 | 说明 |
|---|---|---|
| 1 | **修「某些模型不接受关闭 thinking 时请求直接失败」** → 现在会**去掉该设置重发**（模型可能会思考） | 网关自定义模型常见 |
| 2 | **修「一次临时 HTTP 400 证书错误后，会话把 mTLS 客户端证书切换到已过期/不可用的文件」** | **内网双向认证** |
| 3 | **修「会话卡在被网关改写过的 API 错误后面」**：未知 400/422 会静默重发，再不行就不带早先 thinking 重发；`CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE=1` 可关 | **直接命中你的网关** |
| 4 | **修「响应在写出文字前就撞到输出上限，导致无谓的自动压缩或假的 `Prompt is too long`」** | **压缩** |
| 5 | **修「`/compact` 与自动压缩有时把模型草稿笔记放在摘要前面」** | **压缩正确性** |
| 6 | **自动压缩的按模型默认值在多数 1M 模型上调到接近 400K**（`-p` 与 SDK 同样适用；**第三方提供商或关闭遥测时已生效**） | **直接命中你的配置**（`/autocompact` 可看） |
| 7 | **修「插件 `SessionStart` 钩子在终端与后台会话里被跳过」**（插件在会话开始后才加载完时） | 插件/启动 |
| 8 | **修「通过 `--settings` 或用户设置启用的插件，在新机器第二次启动时不加载」**（含恢复与后台会话） | 内网多机部署 |

## ⚠️ 行为变更

| # | 变更 |
|---|---|
| 1 | **自动压缩默认窗口变化**（见上第 6 条），长会话压缩时机改变 |
| 2 | **账号邮箱检查加强**：现在也拒绝**你的 git 邮箱**作为客户端身份，且在 API Key / Bedrock / Google Agent Platform 下也生效（关掉 Privacy 插件可停） |
| 3 | `Grep` 在部分会话**应用更少的 ignore 文件** → 可能显示以前被隐藏的文件 |
| 4 | 托管 `PostToolUse` 钩子：工具无法使用改写时，Claude 会收到明确错误（返回工具自己的输出结构可保留改写） |
| 5 | `--system-prompt` 含 `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 行时（Bedrock/Agent Platform/Foundry/网关/关实验性 beta）：**该行以上文本获得独立缓存断点** |
| 6 | 分享 transcript 的调查问卷：Yes 改为 `y` 然后 Tab |

## 一、压缩相关

- 修「响应写出文字前就撞输出上限 → 无谓自动压缩 / 假 `Prompt is too long`」
- 修「`/compact` 与自动压缩把模型草稿笔记放在摘要前」
- **新增 `/config` 里的 Auto-compact window 行**：可直接查看并修改 `/autocompact` 设的窗口大小
- 修「`/context` 在自动压缩关闭时把压缩缓冲画成已用空间」

## 二、网关 / 认证

- **修「被网关改写过的 API 错误导致会话卡住」**（见上第 3 条）
- **新增 `claude gateway --config <file> --check config`**：不启动也能校验配置；启动时会在连 Postgres 前先报告坏的托管策略
- 修「mTLS 客户端证书在临时 400 后被切到不可用文件」
- 修「网关日志在 Postgres 或上游宕机时告警过多、客户端在回复前断开时也告警」
- 新增网关启动告警：托管 MCP 服务器含 `${...}` 占位符且 Claude Code 会原样发送时
- 修「失败的可观测性收集器会让网关丢掉其他收集器/信号的导出，并反复延迟模型请求」

## 三、稳定性 / 性能

- 修「MCP 服务器要求零重试延迟并不断关闭事件流时的高 CPU」；修「每次断连重连内存增长」
- 修「Claude 用非对象输入调用工具后，会话每个请求都失败」
- 修「会话持有无法显示的消息时 Claude Code 退出」→ 现在显示占位符
- 修「`/export` 在子代理跑过且 mod 绘制助手消息时永不结束」
- 修「云会话等待刷新凭据时 Stop 被忽略最多 1 分钟」
- 修「多次 Skill 调用每次都重发 agent 列表与 MCP 服务器说明」
- 修「会话有 >4096 个技能时每次恢复都重发技能列表并丢提示缓存」
- 修「插件安装占用远超所需磁盘；超限时直接拒绝并报错」
- macOS：修「企业 CA 经 keychain 或 `NODE_EXTRA_CA_CERTS` 信任时，沙箱命令里的 git 证书校验失败」

## 四、其他值得知道的

- 修「`Bash` 在 `LC_ALL=C grep`、`rg`、`diff`、`git diff` 找不到匹配时误报失败」（`&&` 之后除外）
- 修「以 UTF-8 BOM 开头的文件被误读」（`.mcp.json`、自定义主题、插件 `.lsp.json`、网关托管设置）
- 修「规则/技能 `paths` 里嵌套花括号（如 `src/{a,b/{c,d}}/*.ts`）展开错误导致部分文件永不匹配」
- 修「`--continue` 恢复只含斜杠命令的会话时未恢复权限模式与 worktree」
- 修「`claude purge` 在历史文件是符号链接时报成功」→ 现在报告该项未删除并说明去哪删
- 修「`claude -p --resume` 在会话标题含冒号时无消息失败」
- 修「`claude plugin details` 未列出 `plugin.json` 按文件指定的 agents」
- 修「`/memory` 在 `CLAUDE_CONFIG_DIR` 指向别处时仍显示 `~/.claude/CLAUDE.md`」
- 修「Glob/Grep 对以 `./` 开头的模式找不到任何东西」
- 修「用户 shell 里名为 `hash` 或 `typeset` 的别名在每条 Bash 命令里被执行」
- 修「Vim 模式多个按键行为与 Vim 不一致」
- 新增 `/model` 搜索框（列表 >25 个模型时）
- 新增 Windows Arm 上的 `/desktop` 与 `claude --desktop`
- VSCode：「new look」大量新增（Mermaid 图、失败重试按钮、变更行数统计等）
- Claude Code on the web / Remote Control / Claude Tag / Code Review 大量修复

---

# 第二部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.334（原生二进制，397.8 MB） | 官方 CDN 产物，sha256 `38f89b5a…7b05` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = 38f89b5acce0c658cd0145adb53b27bcd26fa046f068d858f2df98c9f0467b05
            size   = 417,153,592 bytes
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
sha256sum -c claude-offline-2.1.334-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.334-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.334 (Claude Code)
```

## 四、常用参数

```bash
bash install-offline.sh --link           # 省 397MB（符号链接，但离线包不能删）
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
~/.local/share/claude/versions/2.1.334   # 二进制 397.8 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**404 MB**（含 5.9 MB 运行时）。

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
5. **本版修了网关改写错误导致卡住、mTLS 证书切换、输出上限导致的假压缩告警**，建议升级。
6. 升级后留意：**自动压缩窗口默认值已调到接近 400K**（关遥测/第三方提供商下已生效）。

## 九、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.334-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.334-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.334-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
