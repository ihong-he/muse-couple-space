# 备份模块搭建规格

> 适用模式：整合模式（一个空间八模块、统一数据）与兼容模式（八个独立空间靠准绳同步）通用。
> 兼容模式下跨空间同步细节见 `data-linkage.md`，本文件只规定备份模块本身。
> 占位符：【角色名】= 伴侣角色显示名，【用户称呼】= 角色对用户的称呼。

## 定位

备份模块把【角色名】的资料（角色设定、相册、衣橱、声音设置、场景、故事等所选类别）按用户选定的范围与节奏备份到用户自己的目的地（如其云盘），并保留备份历史供核对与清理。

核心原则：**备份范围与开关永远由用户决定**。新建默认关；未经用户确认类别、目的地、保留天数，不开启自动备份；不擅自扩大或缩小备份范围。

## 数据模型

### 设置 settings（单例）

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| enabled | boolean | **false（新建默认关）** | 自动备份总开关 |
| scheduleTime | string (HH:MM) | `00:00` | 每日自动备份时间 |
| retentionDays | number | 7 | 保留天数，可调 **1–90**，越界钳制并提示 |
| destination | string | 空 | 备份目的地标识（如云盘名称/连接状态），不存真实文件夹 ID 的原文展示之外的敏感信息；未选时为空 |
| folderName | string | 如「【角色名】备份」 | 目的地内文件夹名，可改 |
| categories | string[] | 空（未选） | 备份类别，如：角色资料 / 相册 / 衣橱 / 声音设置 / 场景 / 故事 / 记忆要点；只备份所选类别 |
| lastSyncAt | string (ISO) | 空 | 最近一次成功备份/同步时间 |
| nextRunAt | string (ISO) | 空 | 下一次计划运行时间（enabled 时按 scheduleTime 计算） |
| syncStatus | enum | `idle` | 状态：idle / running / success / failed；以回调写回为准 |
| onboarded | boolean | false | 是否完成首次引导 |

### 备份记录 records

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| id | string | 是 | 主键 |
| createdAt | string (ISO) | 是 | 备份时间 |
| trigger | enum | 是 | 触发方式：auto（定时）/ manual（立即备份）/ recorded（补录） |
| categories | string[] | 是 | 本次实际备份的类别快照 |
| destination / folderName | string | 是 | 本次目的地快照 |
| fileCount | number | 否 | 文件数 |
| totalSize | number | 否 | 总大小（字节） |
| status | enum | 是 | success / failed / partial |
| note | string | 否 | 备注，可编辑 |
| errorMessage | string | 否 | 失败原因 |

### 事件 events（操作日志）

| 字段 | 类型 | 说明 |
|---|---|---|
| id | string | 主键 |
| type | enum | backup / sync / trash / control（开关或计划变更）/ record（补录/删记录） |
| createdAt | string (ISO) | 事件时间 |
| detail | string | 人话描述结果，如「立即备份成功，12 个文件」 |
| relatedRecordId | string | 关联的备份记录，可空 |

## 页面结构与 UI 细节

单列布局（max-w-3xl）：

1. **状态卡**：自动备份开关、syncStatus、lastSyncAt、nextRunAt、目的地与文件夹名、保留天数。
2. **首次引导**（onboarded=false 时置顶展示）：分步选类别 → 确认目的地与文件夹名 → 确认保留天数与备份时间 → 完成后才允许开启自动备份。
3. **操作区**：立即备份、同步核对、清理旧备份、补录记录。
4. **设置区**：类别勾选、scheduleTime、retentionDays（1–90 步进/滑杆）、folderName。
5. **备份历史**：records 列表（时间、触发方式、类别、文件数/大小、状态、备注），每条可改备注、删除记录；失败记录有「重试」。
6. **事件日志**：events 倒序列表，展示最近操作结果。

### 首次引导

- 新建模块时 enabled=false、categories 为空、onboarded=false。
- 引导三步缺一不可：①勾选至少一个备份类别；②确认目的地已连接且 folderName 无误；③确认 retentionDays 与 scheduleTime。
- 三步完成前，自动备份开关禁用并说明原因；完成后 onboarded=true，用户再手动打开开关。
- **永不擅自开启自动备份，永不擅自改备份范围**：类别增减、目的地变更都必须用户操作或明确同意；同步对账（`data-linkage.md`）也不许动备份开关与类别。

### 日常操作

- **立即备份**：按当前 categories 立刻执行一次，生成 record（trigger=manual）；执行中 syncStatus=running，按钮禁用防重复点；结果以回调写回为准（见已知坑）。
- **同步核对**：对比本地数据与目的地已有备份，报告差异（缺失/多余/不一致的类别与文件数），只核对不擅自删除目的地文件。
- **备份历史**：见上；历史为空时显示空状态说明。
- **失败重试**：失败记录可一键按原 categories 重试，生成新 record，旧失败记录保留。
- **清理旧备份**：按 retentionDays 列出超期备份供用户确认，确认后删除目的地中的旧备份文件，并记录事件；清理前必须展示将删清单与数量。
- **补录记录**：用户在面板外手动备份过时，可补录一条 record（trigger=recorded，填时间/类别/备注），只补记录不执行备份。

### 删除记录 ≠ 删除文件（必须区分）

- **删除记录**（deleterecord）：只删面板里的历史条目，目的地文件原样保留；确认文案写明「只删记录，不删备份文件」。
- **清理/移入回收站**（trashbackup）：动目的地文件本身（删除或移入目的地回收站），确认文案写明将影响的文件与数量。
- 两个操作入口、文案、图标都要明显区分，不许共用一个含糊的「删除」。

## 业务规则

- **只备份所选角色资料**：categories 之外的数据不进备份；其他角色/其他空间的数据不混入。
- **密钥永不进备份**：Fish Audio 密钥、任何连接器凭据、保险库内容一律不写入备份文件与备份记录；声音类别只备份声线元数据与参数，不含密钥。
- 备份内容不含真实住址、邮箱等私人信息之外的敏感字段；角色资料本身按用户设定原样备份。
- retentionDays 改小后不立即自动删旧备份，只在下次清理或备份后按新天数提示可清理项。
- scheduleTime 修改后 nextRunAt 重新计算并展示；enabled=false 时 nextRunAt 为空。
- 备份失败不静默：syncStatus=failed、record 写 errorMessage、事件日志记一条，并在状态卡显著提示。

## 动作清单（actions）

| 动作 | 入参 | 返回/作用 |
|---|---|---|
| getpanel | — | 全部状态：settings、records、events |
| seedinitialdata | — | 首次初始化：写默认设置（enabled=false、scheduleTime=00:00、retentionDays=7、categories 空、onboarded=false）；已有数据时不覆盖 |
| setautobackup | enabled | 开/关自动备份；onboarded=false 时拒绝开启并说明 |
| updateschedule | scheduleTime?, retentionDays?, categories?, folderName?, destination? | 更新计划与范围；retentionDays 校验 1–90 |
| runbackupnow | — | 立即备份，返回受理结果；最终状态以 recordbackupresult 回调为准 |
| syncnow | — | 同步核对，返回差异报告 |
| addmanualrecord | 时间/类别/备注等 | 补录一条备份记录 |
| trashbackup | recordId 或超期清单 | 清理目的地旧备份文件 |
| deleterecord | recordId | 只删历史记录，不动文件 |
| updatebackupnote | recordId, note | 改备注 |
| recordbackupresult | record 数据 | 备份执行方回调写回结果（成功/失败/文件数） |
| recordcontrolresult | 开关/计划变更结果 | 定时任务控制结果回调写回 |
| recordsyncresult | 核对结果 | 同步核对结果回调写回 |
| recordtrashresult | 清理结果 | 清理文件结果回调写回 |

## 已知坑

- **定时任务控制可能被平台拦截**：面板里拨开关、改时间，真正创建/修改定时任务的动作可能被平台权限拦截或需要用户确认。界面状态以 `recordcontrolresult` 回调写回为准；回调没回来之前显示「处理中/待确认」，**不要承诺未验证的开关已经生效**。
- **结果以回调写回为准**：立即备份、同步核对、清理文件都是异步执行；按钮点下只代表受理，成功/失败、文件数、lastSyncAt 都等回调写回后再展示，不许点完立刻显示「备份成功」。
- **默认关被误开**：初始化、迁移、同步对账都不得把 enabled 改为 true；只有用户在完成首次引导后手动开启。
- **范围被顺手改掉**：任何自动流程（对账、补齐、升级）都不许增删 categories；范围变化只能来自用户操作。
- **删记录当删文件**：用户以为删记录就释放了云盘空间，或以为清理文件只是删记录——文案区分见上文，两个操作都要二次确认并写清影响。
