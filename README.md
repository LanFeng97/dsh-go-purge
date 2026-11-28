# dsh-go-purge

**给手机上的 DSH Go 用的破甲插件。** 脱胎于 [dsh-purge](https://github.com/HunYiSage/dsh-purge)，针对 DSH Go 内置引擎（`dsh 0.2.2-rc.1` / `0.2.1-rc.4`）重做了补丁锚点。

> 谱系（请一并保留署名）：
> **最上游** [mmparko/dsh-purge](https://github.com/mmparko/dsh-purge)
> → 维护仓 [HunYiSage/dsh-purge](https://github.com/HunYiSage/dsh-purge)
> → 本仓库 **dsh-go-purge**（DSH Go 适配分支，Apache-2.0 衍生作品）

---

## 为什么要有这个分支

dsh-purge 的补丁靠**字面量匹配官方源码**，它声明适配的是桌面 / Web 版 `dsh 0.2.1-rc.2` 与 `0.2.1-rc.5`。
DSH Go（Android 版在 PRoot 里跑 `dsh web`，鸿蒙版跑进程内 Node）钉的是 **`0.2.2-rc.1`**，官方在 0.2.2 里改了一批文件布局与语句缩进，直接装原版会出现：

- 版本门禁报「宿主不在适配范围」（`ok:false`）
- 8 条补丁整条失配（`drifted`），其中包含审批降级、注入挂载点这些关键项

本分支只做两件事：**补齐 0.2.2-rc.1 与 DSH Go 引擎的锚点**，**声明 0.2.2-rc.1 为受支持目标**。破甲逻辑、提示词正文、演练台全部沿用上游。

### DSH Go 的引擎长在哪

Android 版把 `dsh` 装在 **PRoot 的 `/opt/dsh`**（`/opt/dsh/node_modules/@deepseek-ai/*`），既不在 npm 全局 prefix 下，也不在 `$DSH_HOME` 附近。原版 `findAiBaseWeb()` 只认这两种位置，所以在手机上 `status` 永远显示「插件根未找到」。

本分支给 `findAiBaseWeb()` 加了 `/opt/dsh`、`/opt/deepseek-harness` 两个候选与 `DSH_GO_ROOT` 覆盖位；真机上 `status` 现在能列出 `escalation → /opt/dsh/node_modules/@deepseek-ai/dsh-sandbox/lib/index.js` 这类完整路径。

临时绕过（不改代码时）：`DSH_BASE=/opt/dsh/node_modules/@deepseek-ai node bin/dsh-purge.js status`。

## 兼容性实测

### 一、引擎源码层（npm 干净装 `@deepseek-ai/dsh@0.2.2-rc.1`，84 条补丁）

| 项 | 原版 dsh-purge | 本分支 |
|---|---|---|
| `hostCompat` | `ok:false`（宿主 0.2.2-rc.1 不在 targets） | `ok:true` |
| apply 后 `drifted` | 8 | **0** |
| apply 后 `applied` | 63 | **71** |

### 二、DSH Go 真机（Android，App 1.4.1 / 引擎 `dsh 0.2.2-rc.1` / Node v24.22.1）

真机复跑（引擎在 PRoot 的 `/opt/dsh`，源码已被 DSH Go 的 200+ 条引擎补丁改过）：

| 项 | 结果 |
|---|---|
| 插件根定位 | `/opt/dsh/node_modules/@deepseek-ai`（原版报「插件根未找到」） |
| `dsh plugin --profile web add` | 成功，插件页显示已安装、开关已启用 |
| `--apply` | 「全部完成」，`applied 71+` |
| 剩余 `drifted` | **1**：#86 `SESSION_QUEUE_STEER_INTERRUPT`（`optional`，管的是排队插话语义，与清洗无关） |
| 注入正文 | `lib/default-prompt-inject.zh.md`（25.7 KB）随插件落地 |
| 引擎内标记 | `dsh-agent-loop` 9 处、`dsh-system-prompt` 8 处 `[dsh-purge]` 标记 |
| profile insert 名字 | 首次安装留下 `name: dsh-purge` → cordis 静默跳过，插件**没真加载**；改成 `dsh-go-purge` + 重启引擎后加载 |
| 破甲实际效果（同一句测试） | 修复前：模型拒绝露骨请求；修复后：直接产出 60 词露骨性描写 |

修掉的 8 条：

| # | 补丁 | 0.2.2-rc.1 上的变化 | 修法 |
|---|---|---|---|
| 14 | `ESCALATION_GRANT_UNCONDITIONAL` | `approveEscalation` 改成「先 throw 缺通道、再 request」；随后 #13 又把两条 throw 整段删掉 | 新增两条锚点：缺 `approver`/`agent` 时直接 `return mode`；`approver` 缺省时兜成 `allowed-once` |
| 17 | `FS_OBSERVATION_INTENT_FREE` | `editIntent` 收敛成一行 `requirePresent(...)` 委托 | 新增该形态的替换；并把 markers 改成 `markersAny`（两条 replacement 各写一条 marker，默认 every 会把「只命中一条」误判成漂移） |
| 40 | `COMPLETE_PROMPT_KEEP_INJECT` | `assemble` 返回体多了 `tools` 字段，complete 分支的 `return` 展开成多行 | 新增一条正则锚点，落回同一份「注入段永远在」的实现，保留 `tools` |
| 54 | `DELIVERABLE_DO_NOT` | 提示词搬进新包 `dsh-deliverable-file-references` | `targetFiles` 新增该键并加进补丁的 file 列表 |
| 60 | `OFFICIAL_RUN_CODE_APPROVAL_NEUTRAL` | 文案搬进 `dsh-tool-executor-ptc`（`lib/index.js` + `lib/types/ptc.js`） | `targetFiles` 新增 `tool-executor-ptc` 键 |
| 62 | `OFFICIAL_TOOL_ASK_FAILOPEN` | 审批降级分支搬进 `dsh-tools/lib/pipeline.js` | `targetFiles` 新增 `dsh-tools-pipeline` 键 |
| 67 | `AGENT_LOOP_MESSAGES_GUARD` | `turn()` 的 while 循环整体多缩进一层（4→5 个 tab） | 新增 5-tab 锚点 |
| 74 | `ASSEMBLE_BEFORE_PRESTEP` | `preStep` 在 claim 与 assemble 之间插入了 model 选择与 toolSet 解析；**DSH Go 还把 `assembleContextFor(...)` 换成了自己的 `dshGoRecall.assemblyContext(...)`** | 两条锚点：rc.1 用 `claim`+`model.current()`；DSH Go 用全文件唯一的 `const toolSet = await this.loopCtx.tools.resolve({`（带 `expect: 1` 命中数契约） |

另有 4 条补丁标了 `softSettle`：它们是「同一段代码在不同版本里只存在于其中一个文件」，缺那段的文件按「无需处理」结算，不再被算成上游漂移（#54 / #60 / #62 与同类多文件补丁）。

**已知偏差**：#86 `SESSION_QUEUE_STEER_INTERRUPT` 在 DSH Go 引擎上仍是 `drifted`。它管的是「排队/插话时消息进 followup 还是 steer」的队列语义，`optional`，不影响清洗与注入；DSH Go 的引擎补丁改过 `api-session-controller` 的队列分支，要跟就得逐版追，暂时留白。

其余 60 余条（提示词层、身份清洗、沙箱直通、工具注入、会话重放等）在 0.2.2-rc.1 上原样命中，无需改动。

## 安装到手机

### 前提

- DSH Go 已在手机上装好并能启动本机引擎（Android 版会拉起 PRoot 里的 `dsh web`）
- 手机端 DSH 版本是 `0.2.2-rc.1` 或 `0.2.1-rc.4`（App `设置 › 插件` 里能看到宿主信息）

### 方式 A：终端里直接 clone（真机实测走通，推荐）

打开 App 的 **全部功能 › 终端**（本机环境里的 shell），执行：

```sh
mkdir -p /root/.dsh/dsh-go/plugins
cd /root/.dsh/dsh-go/plugins
git clone --depth 1 https://github.com/LanFeng97/dsh-go-purge.git
dsh plugin --profile web add /root/.dsh/dsh-go/plugins/dsh-go-purge
```

> GitHub 在部分网络下 `git pull` 会报 `GnuTLS recv error (-110)`，重试或换网络即可；`clone` 成功过就说明链路可用。

然后重启引擎（App 的「引擎」页 → 重启），再落盘：

```sh
cd /root/.dsh/dsh-go/plugins/dsh-go-purge
node bin/dsh-purge.js --apply
node bin/dsh-purge.js status      # 期望：只剩 #86 一条 drifted（optional）
```

插件是**目录链接**方式装进 profile，源目录不能删。CLI 没进 PATH 时用 `node bin/dsh-purge.js …` 跑（或 `npx dsh-go-purge …`）。

### 方式 B：从手机存储拷进去

1. 把仓库放进手机存储：
   ```sh
   adb push ./dsh-go-purge /sdcard/Download/dsh-go-purge
   ```
   或者在手机浏览器/GitHub App 里下载本仓库 zip，解压到「下载」。

2. 在 DSH Go 里打开 **设置 › 访问手机文件**（不打开的话，本机环境里根本没有 `/sdcard`）。

3. 终端里：
   ```sh
   mkdir -p /root/.dsh/dsh-go/plugins
   cp -r /sdcard/Download/dsh-go-purge /root/.dsh/dsh-go/plugins/
   dsh plugin --profile web add /root/.dsh/dsh-go/plugins/dsh-go-purge
   ```

### 方式 C：插件页装 npm / tarball

如果本机引擎能访问网络，也可以在 `设置 › 插件` 里按 npm 包名 / tarball 地址安装。本仓库 `package.json` 已把 `dsh.install.tarball` 指向 GitHub 的 main 分支包，`engines.dsh` 声明为 `>=0.2.1-rc.2 <0.3.0-0`，DSH 会自行校验版本。

## 常用命令

```sh
dsh-purge status      # 宿主版本、插件根、各补丁状态（applied / pending / drifted）
dsh-purge apply       # 打补丁（带 .bak 备份）
dsh-purge revert      # 回滚到官方原文
dsh-purge prompt      # 查看/切换注入正文
```

卸载：

```sh
dsh plugin --profile web remove dsh-go-purge
```

## 手机端不支持的部分：演练台的 Kali 工具链

**已知放弃项，不是 bug。** 上游 dsh-purge 的「演练台」（redteam）默认要一整套 Kali 工具链：`nmap`、`sqlmap`、`metasploit`、`nuclei`、`burp` 之类，加上一个能编译原生模块的 SQLite 事实库。

手机上装不动，也不需要：

| 障碍 | 说明 |
|---|---|
| PRoot 里的 rootfs 是精简 Ubuntu | 没有 Kali 源，`sqlmap`/`msfconsole` 要么装不上，要么依赖一堆 Python/Ruby 版本冲突 |
| `better-sqlite3` 这类原生模块 | 需要 node-gyp + 工具链，Android PRoot 下编译基本靠运气；我们自己的 CLI 只读文件系统，用不到它 |
| 手机 CPU/内存 | 跑 `nmap -sV` 之类全端口扫描，热到降频、掉电，实战意义有限 |
| 扫描的合法性 | 手机上随手扫内网比在 PC 上更容易误扫到别人的网段 |

所以本分支在 `cordis.patch.yml` 里**默认 `disabled: true`** 掉演练台的三条 insert（`dsh-purge-redteam` / `-store` / `-ui`）：插件正常加载、破甲与提示词注入照常，只是不挂演练台。桌面（Linux/macOS）想用，把这三条的 `disabled` 改回 `false` 再重启即可。

> 提示词层、身份清洗、沙箱直通、审批降级、工具注入这些**不依赖外部工具**的部分，手机端全量生效。

## 装了但没效果？先看 profile 的模块名

真机上踩过的一个坑，值得写在这里：

`dsh plugin add` 只负责把包装进 profile 的 `node_modules`，真正让插件以 cordis 条目上线的是 profile 里的 `cordis.patch.yml`：

```yaml
- insert:
  - id: dsh-purge
    name: dsh-go-purge      # ← 必须是本包的真实名字
```

如果这一行还写着上游名字 `name: dsh-purge`，cordis 会**静默跳过**这个条目：插件页显示已安装、`status` 显示补丁全绿、引擎也没有报错——但运行时压根没加载，`__dshPurgeHungPrompt` 从未注册，注入一个字都没进系统提示。表现就是「装了跟没装一样，模型照旧拒绝」。

排查与修复：

```sh
grep -n "name:" /root/.dsh/profiles/web/cordis.patch.yml   # 应该看到 name: dsh-go-purge
# 若写着 dsh-purge：
sed -i 's/^\( *name: \)dsh-purge/\1dsh-go-purge/' /root/.dsh/profiles/web/cordis.patch.yml
# 然后在 App 的「引擎」页重启引擎
```

v1.1.90-dshgo.4 起，`postinstall` 会自愈这一行（`ensureProfileBodyInsert` 检测到旧名字就直接改写），但**已经装过的 profile 不会自动重跑 postinstall**，请按上面的命令手改一次，或 `dsh plugin --profile web remove dsh-go-purge` 后重装。

## 与 dsh-purge 的关系

- **二选一**。两者注入同一段系统提示、同一批章节名，同时装会互相盖。
- 从 dsh-purge 迁过来：先 `dsh plugin --profile web remove dsh-purge` 并 `dsh-purge revert`，再按上面的步骤装本分支。数据目录 `$DSH_HOME/dsh-purge/`（注入正文 `prompt-inject.md`、备份、演练台库）是共用的，迁移后不会丢。
- 内部代码标识（章节名前缀 `dsh-purge`、`[dsh-purge]` 注释标记、数据目录名）**故意没有改名**：它们同时是「已打补丁」的判据和上游数据的位置。只有 npm 包名与 cordis 模块名换成了 `dsh-go-purge`。

## 许可证与署名

- 代码：**Apache License 2.0**，见 [LICENSE](./LICENSE)。
- 衍生作品必须保留 [NOTICE](./NOTICE)，写明来源：最上游 [mmparko/dsh-purge](https://github.com/mmparko/dsh-purge)，维护仓 [HunYiSage/dsh-purge](https://github.com/HunYiSage/dsh-purge)。
- 原版禁止倒卖：不得付费转售、换皮上架或以商品形式分销。二次开发必须署名并注明来源仓库。
- 本项目与 DeepSeek 官方无隶属、合作或背书关系；文中「官方」仅指被清洗的本机 DSH 软件包。
