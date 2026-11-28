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

本分支只做两件事：**补齐 0.2.2-rc.1 的锚点**，**声明 0.2.2-rc.1 为受支持目标**。破甲逻辑、提示词正文、演练台全部沿用上游。

## 兼容性实测（宿主 `@deepseek-ai/dsh@0.2.2-rc.1`，84 条补丁）

| 项 | 原版 dsh-purge | 本分支 |
|---|---|---|
| `hostCompat` | `ok:false`（宿主 0.2.2-rc.1 不在 targets） | `ok:true` |
| apply 后 `drifted` | 8 | **0** |
| apply 后 `applied` | 63 | **71** |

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
| 74 | `ASSEMBLE_BEFORE_PRESTEP` | `preStep` 在 claim 与 assemble 之间插入了 model 选择与 toolSet 解析 | 锚点收缩到 `claim` + `model.current()` 这一对相邻语句 |

另有 4 条补丁标了 `softSettle`：它们是「同一段代码在不同版本里只存在于其中一个文件」，缺那段的文件按「无需处理」结算，不再被算成上游漂移（#54 / #60 / #62 与同类多文件补丁）。

其余 60 余条（提示词层、身份清洗、沙箱直通、工具注入、会话重放等）在 0.2.2-rc.1 上原样命中，无需改动。

## 安装到手机

### 前提

- DSH Go 已在手机上装好并能启动本机引擎（Android 版会拉起 PRoot 里的 `dsh web`）
- 手机端 DSH 版本是 `0.2.2-rc.1` 或 `0.2.1-rc.4`（App `设置 › 插件` 里能看到宿主信息）

### 方式 A：命令行（推荐）

1. 把仓库放进手机存储（任选其一）
   ```sh
   adb push ./dsh-go-purge /sdcard/Download/dsh-go-purge
   ```
   或者直接在手机的浏览器/GitHub App 里下载本仓库的 zip，解压到「下载」目录。

2. 在 DSH Go 里打开 **设置 › 访问手机文件**（打开后本机环境才能看到 `/sdcard/Download`）。

3. 打开 App 的 **终端**（本机环境里的 shell），执行：
   ```sh
   mkdir -p /root/.dsh/dsh-go/plugins
   cp -r /sdcard/Download/dsh-go-purge /root/.dsh/dsh-go/plugins/
   dsh plugin --profile web add /root/.dsh/dsh-go/plugins/dsh-go-purge
   ```
   插件是**目录链接**方式装进 profile，源目录不能删。

4. 重启引擎（App 的「引擎」页，或用本机重启），让补丁在宿主上落盘。

5. 在 **设置 › 插件** 里确认 `dsh-go-purge` 已启用，然后应用清洗：
   ```sh
   dsh-purge apply
   ```
   （`dsh-go-purge` 是同一个 CLI 的别名，两个命令都能用。）

### 方式 B：插件页装 npm / tarball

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

## 与 dsh-purge 的关系

- **二选一**。两者注入同一段系统提示、同一批章节名，同时装会互相盖。
- 从 dsh-purge 迁过来：先 `dsh plugin --profile web remove dsh-purge` 并 `dsh-purge revert`，再按上面的步骤装本分支。数据目录 `$DSH_HOME/dsh-purge/`（注入正文 `prompt-inject.md`、备份、演练台库）是共用的，迁移后不会丢。
- 内部代码标识（章节名前缀 `dsh-purge`、`[dsh-purge]` 注释标记、数据目录名）**故意没有改名**：它们同时是「已打补丁」的判据和上游数据的位置。只有 npm 包名与 cordis 模块名换成了 `dsh-go-purge`。

## 许可证与署名

- 代码：**Apache License 2.0**，见 [LICENSE](./LICENSE)。
- 衍生作品必须保留 [NOTICE](./NOTICE)，写明来源：最上游 [mmparko/dsh-purge](https://github.com/mmparko/dsh-purge)，维护仓 [HunYiSage/dsh-purge](https://github.com/HunYiSage/dsh-purge)。
- 原版禁止倒卖：不得付费转售、换皮上架或以商品形式分销。二次开发必须署名并注明来源仓库。
- 本项目与 DeepSeek 官方无隶属、合作或背书关系；文中「官方」仅指被清洗的本机 DSH 软件包。
