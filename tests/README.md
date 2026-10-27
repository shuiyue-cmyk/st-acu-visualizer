# 前端测试

零依赖（只用 Node 内置 `fs` / `vm` / `path` / `child_process`）。这是单文件前端扩展，
引入 vitest/jest 只会让「clone 下来就能 `node` 跑」这个属性失效。

```bash
node tests/run-all.js                                     # 全部（除跨仓契约）
node tests/run-all.js --db <TT库> --db <ST库>              # 附带数据库契约探针
node tests/run-all.js --only write-identity               # 只跑名字匹配的
node tests/run-all.js -- <某个 index.js>                  # 针对被改坏的副本跑（注入实验用）
python tests/sabotage-matrix.py                            # 注入矩阵：验证测试本身有没有牙齿
```

## 三条硬规矩

**1. 测真实源码，不测复制品。**
所有行为测试都用 `helpers/extract.js` 从 `index.js` 里**抽取真实代码区间**，
注入依赖后在 `vm` 里以 `'use strict'` 执行。理由是本项目踩过的两次坑：
复制实现的测试证明的是副本（生产改了它照样绿）；只 grep 源码字符串的断言
在任何行为保持的重构下都会红。`vm` 沙箱刻意用 strict —— 历史上两次
「`node --check` 通过、运行时炸」都是 strict 下的 `ReferenceError`
（丢了 `const` 声明 / 悬空标识符），非 strict 会静默建全局变量把问题盖掉。

**2. 每个契约只有一个 owner。**
保存路径拆成 `save-pipeline`（Impl=写不写/写到哪，Wrapper=并发排队），
只读开关只有 `read-only-gates` 拥有。两个套件不重复守同一契约。

**3. 测试名字不许承诺超出输入的东西。**
两个真实踩过的例子：`n ≤ 40 全采样` 其实是 `content.length ≤ 40`
（数据行 + 表头，step=ceil(n/40)）；把 `null` 放在标题位上时表卡片渲染器
整格跳过，断言会「因为什么都没渲染」而假通过。这类名字看起来在守契约，
实际什么都证明不了。

## 套件与所守契约

| 套件 | 守什么 | 关键手法 |
|---|---|---|
| `extract-self` | **抽取器自身**：花括号配平（正则字面量 / 模板串插值 / 注释里的括号）、未闭合块注释不死循环、锚点不唯一必须报错、`sliceDecl` 不吞下一条声明 | 抽取器是全套的地基：配平错一个括号就会抽错代码，而断言仍全绿 |
| `tt-host-coupling` | **宿主契约**（TT 2.4.0；fault 入口与 2.3.0 逐字一致）：消息选择器必须是 `#chat` 直属子 `.mes`（同 `directMessages()` 的 `:scope > .mes`）；`detectTTBounded` 三条路径；bounded 下不得直挂 `#chat`（那是宿主唯一真实 fault 入口 `unknown direct child`）；不复用宿主选择器类名（`mes_text` / `mesIDDisplay`） | 假 DOM 证明 `:scope > .mes` 与后代选择器会分叉；`detectTTBounded` 真跑三条路径（含抛错 fail-safe） |
| `options-ownership` | **行动选项归属**（V17.7.5 用户定的规则：当且仅当最新楼层是 AI 楼、且这一楼有自己的选项时才显示）：最新楼层身份（跳过隐藏/系统楼、用户楼为 null、含 swipe_id 与 send_date）；生成中的数据变化（DB 回退到上一楼）不认领；用户实报场景逐步回放；滑动/滑回/删楼重生成；quiet/dryRun 不算前台生成；停止生成撤销「发送时先藏」；拿不到 chat 时保持旧行为；**首页（没有打开的聊天）时宿主塞进 chat[] 的助手欢迎语不算楼层**（V17.7.7 用户实报） | 真实的 `trySubscribeFloorEvents` 订阅到假事件总线，按宿主事件顺序回放；假计时器异步排队（同步执行会掩盖「已排程」标记清不掉）。O-7 是源码顺序检查（`renderInterface` 体量太大无法整体进 vm），如实标注 |
| `tt-virtualization` | **虚拟化下嵌入块的生命周期**（不 fault 之后面板还对不对）：只有 `.mes` 增删算楼层变动、spacer 重插不算；「最新 AI 楼」按 `chat[]` 认定、未挂载返回 null；楼层重建后补挂（缺块才重渲染、同目标只补一次、选项按归属规则判断要不要补）；补挂重渲染后不再拿旧 wrapper 归位；嵌入块插在同楼主面板之上；`closePanel` 虚拟化下不写回 scrollTop | 自带极简假 DOM + 假 jQuery，真跑 `handleChatMutation` 等真实源码；V-2 含「DOM 倒序法会挑中历史楼」对照组 |
| `write-identity` | 身份闸门的**锚点/基准分工**（锚点=用户所见取缓存、基准=DB 现状取活引用）；row_id/表头不符→拒；空串表头参与比对；catch 必须 fail-closed；脏数据 fail-closed；活引用不可用时回退 | 活引用与缓存克隆是**两个不同对象**；含一个「锚点也读活引用则闸门恒过」的对照组，证明测试有区分力 |
| `row-edit-two-phase` | 整行编辑先校验后落笔：空表头列、与 DB 提交选项同名的列一律拒提交并说明；提交键用原始表头；身份闸门基准取活引用 | 假 `dialog` 提供 `find('textarea').each`；live/cache 分离 |
| `cell-edit-guard` | 值未变则不写库/不动 DOM；`null≡''`、`0≢''`；读不到旧值时 fail-open 不吞写入；写失败回滚 | Proxy 间谍区分「读属性」与「真正调用」 |
| `cache-freshness` | 活引用隔离；同 key 整表原地替换必须检出；未变时复用缓存；`dataVersion` 语义；采样边界如实钉住 | **不桩** `sheetFingerprints`/`cloneTableDataPartial`，注入计数版 `structuredClone` |
| `data-plumbing` | `processJsonData` 以**表名**为键、跳过表头行、**不改传入对象**（批量删会把 DB 活引用喂进来）；`lightFingerprint` 的轮询变更检测 | 函数直接吃**同一个对象实例**（不 JSON 序列化，否则 mutate 失效、身份断言测不到） |
| `read-only-gates` | 只读时三条写库路径（impl / `insertRow` / 批量 `deleteRow`）一条都碰不到；批量删期间 `bulkOpActive` 挂起通知；查看交互完好；DB 通知仍注册得上 | Proxy 间谍 + 循环内状态观察点；批量删分支按「`deleteRow` 之前最后一次命中」锚定 |
| `render-cells` | DB 的 `null` 不渲染成字面量；`0`/`false` 不被吞；`cellStr` 作用域完整；>50 阈值；表头下标与标题格跳过；`<` `"` `'` `&` 四类转义 | 两处渲染语句**分档**（表卡片 vs 快速查看契约不同）；异常被捕获，不崩套件 |
| `save-pipeline` | 精确写被拒**绝不**降级全量 import；行下标 1-based；缺 `sheet_*` 键拒存；保存串行化且失败不吞后续 | 断言「间谍记录到的调用参数」而非源码字符串 |
| `manual-update-contract` | 手动填表**必须**显式传 `{confirm:true}`（ST 1.0.0 起无参调用会 `skipConfirm`，跳过那道「会删除 checkpoint」的高风险确认框）；恰好一处调用点；旧签名忽略多余实参 | 真跑调用表达式验证实参确实传到 DB |
| `db-contract` | 跨仓公开 API 契约：13 方法在位、`exportTableAsJson` 返回**活引用**、null 表示、1-based 行下标、`parseMutationOptions_ACU` 从 `rowData` 读选项、DB 侧显式跳过 `isImportMode`、撞名 fail-loud | 直接读数据库源码；**每条断言打印它匹配到的文件与片段**（存在性断言光看 PASS 无意义）；给了路径却不存在 → 硬失败；语料为空 → 硬失败 |

## 注入矩阵（`sabotage-matrix.py`）

**55 处真实缺陷注入，55 处全部被至少一个套件发现。** 这份矩阵是本仓测试有效性的唯一客观证据；
改动测试或生产代码后请重跑，退出码非 0 表示「有注入无人发现」**或**「有注入锚点已失效」。

<details>
<summary>展开（第一批：作者自己的心智模型内）</summary>

```
✓ 采样步长改坏（只采首行+末行）                      → cache-freshness
✓ 第三信号从早退条件摘掉（= V17.6.10 之前）           → cache-freshness
✓ 第三信号基准提前到早退判定之前                      → cache-freshness
✓ 删掉第三信号的状态声明（= 悬空引用）                → cache-freshness
✓ 身份复验改回读缓存克隆（= 静默覆盖回归）            → write-identity
✓ 身份复验改回读缓存克隆（批量删快照）                → read-only-gates
✓ 删掉单元格等值判据（= V17.6.10 之前：无条件写）     → cell-edit-guard
✓ modelReadable 无条件为真（吞合法写入）              → cell-edit-guard
✓ 整行编辑：去掉空表头拒提交（= 两段式之前）          → row-edit-two-phase
✓ 整行编辑：去掉保留名列拒提交                        → row-edit-two-phase
✓ 整行编辑：提交键改用 trim 后的表头                  → row-edit-two-phase
✓ 整行编辑：身份闸门基准改回缓存克隆                  → row-edit-two-phase
✓ 渲染退回 String(cell)（null 渲染成字面量）         → render-cells
✓ 删掉 cellStr 声明（node --check 查不出）            → render-cells
✓ 删掉只读闸门（insertRow 直连路径）                  → read-only-gates
✓ hasPreciseApi 探测失效 → 降级全量 import（整库回退）→ save-pipeline
✓ 保存不再串行化（并发覆盖）                          → save-pipeline
```

</details>

<details>
<summary>展开（第二批：来自独立复核，全部落在上述心智模型<b>之外</b>）</summary>

```
✓ readRowId 也改读活引用（锚点塌缩：改所见却写另一行）   → write-identity
✓ 身份复验去掉活引用回退（老库直接取不到数据）          → write-identity
✓ verifyRowIdentity 的 catch 改成 fail-open            → write-identity
✓ expectedHeader 改成真值判断（空串表头列位移漏拦）     → write-identity
✓ processJsonData 键换成 sheetId（表名索引全取不到）    → data-plumbing
✓ lightFingerprint 恒返回空串（轮询再也发现不了变化）   → data-plumbing
✓ 表头下标错位 headers[cIdx-1] → headers[cIdx]        → render-cells
✓ 不再跳过标题格（标题被重复渲染）                     → render-cells
✓ escapeHtml 去掉单引号转义（可逃逸属性）              → render-cells
✓ 批量删期间不再挂起通知（data_replace 冲突源）        → read-only-gates
```

</details>

<details>
<summary>展开（第五批：TT 宿主耦合）</summary>

```
✓ 消息选择器退回后代语义（与宿主 directMessages 边界不一致）   → tt-host-coupling
✓ 归位逻辑退回 $chat.find 语义（后代选择器）                → tt-host-coupling
✓ 删掉 detectTTBounded 的 localStorage 老宿主兜底            → tt-host-coupling
✓ detectTTBounded 的 catch 不再 fail-safe 到 bounded         → tt-host-coupling
✓ 前端自造 class 混入宿主选择器类名 mes_text                 → tt-host-coupling
```

</details>

<details>
<summary>展开（第六批：V17.7.4 TT 虚拟化下的嵌入块生命周期）</summary>

```
✓ 最新 AI 楼退回 DOM 倒序法（往上翻时挂到视口里的历史楼）       → tt-virtualization
✓ spacer-only 变动不再跳过（每次投影提交多一次强制重排）       → tt-virtualization
✓ 楼层判定把 spacer 也算成楼层变动                             → tt-virtualization
✓ 补挂重渲染后仍拿旧 wrapper 归位（插回一份脱离的旧面板）       → tt-virtualization
✓ 补挂去掉同目标只补一次的护栏（注入失败时反复重渲染）         → tt-virtualization
✓ 嵌入块退回直接 append 到主面板之后（下一次变动面板跳动）     → tt-virtualization
✓ closePanel 虚拟化下仍写回 scrollTop                          → tt-virtualization
✓ 归位逻辑退回 $chatNode.find 语义（后代选择器）               → tt-host-coupling
```

（第六批原有两条「发送后隐藏」相关注入，随 V17.7.5 改为按归属楼显隐而移除，改由第七批覆盖。）
最后一条是 V17.7.3 的漏网：当时 T-1 的正则只认 `$chat.find`，归位逻辑里两处
`$chatNode.find('.mes')` 没被拦下，本轮改为匹配任何 `$chat*` 变量名。

</details>

<details>
<summary>展开（第七批：V17.7.5 选项归属，用户实报「新 AI 楼生成中显示上一楼选项」）</summary>

```
✓ 补挂选项不看归属规则（把不该显示的旧选项挂回来）             → tt-virtualization
✓ 选项显隐不看归属楼（= 修复前：最新楼是 AI 楼就显示）         → options-ownership
✓ 生成中的数据变化也认领归属（DB 回退的上一楼选项挂到新楼）     → options-ownership
✓ 楼层身份不含 send_date（删楼后同楼号重生成仍显示旧选项）     → options-ownership
✓ 楼层身份不含 swipe_id（滑到新回复仍显示旧选项）              → options-ownership
✓ 隐藏/系统楼不再跳过                                          → options-ownership
✓ quiet 后台生成也算前台生成                                   → options-ownership
✓ 停止生成不撤销「发送时先藏」                                 → options-ownership
✓ 该藏时不移除已挂的选项                                       → options-ownership
✓ 渲染不经归属门控（= 修复前的按钮生成条件）                   → options-ownership
```

「隐藏/系统楼不再跳过」第一版**无人发现**：用例里的隐藏楼恰好是用户楼，跳不跳结果都是 null。
改成隐藏的非用户楼后才有区分力——又一次说明矩阵要跑，不能凭用例名字判断有没有牙齿。

</details>

<details>
<summary>展开（第八批：V17.7.7 首页助手欢迎语被当成 AI 楼，用户实报「关掉聊天后首页还有选项」）</summary>

```
✓ 首页仍返回欢迎页的 chat[]（选项归属到欢迎语）                → options-ownership
✓ 嵌入目标不判首页（仪表盘/选项挂到欢迎语上）                  → options-ownership
✓ 「全部 AI 楼」范围不判首页                                   → options-ownership
✓ 没有聊天 ID 不再视为首页                                     → options-ownership
```

</details>

<details>
<summary>展开（第三批：V17.7.2 因 ST 库 1.0.0 引入的回归）</summary>

```
✓ manualUpdate 退回无参调用（跳过高风险确认框）          → manual-update-contract
```

</details>

第二批的由来值得记住：**第一批 17 条全绿时，套件仍有 10 处真实盲区**，
因为它们全在作者自己的心智模型里，而注入矩阵只会覆盖「已经想到的缺陷」。
所以矩阵的通过率**不能外推**为测试有效性——它只证明「想到的那些确实测到了」。

## 已知的「测不到」的地方（如实记录，不假装覆盖）

- **采样盲区**：`content.length > 40` 时指纹按 `ceil(n/40)` 步长抽样，
  仅未采样中间行的值变化不会被检出。`cache-freshness` 的 C-6 如实钉住这条边界，
  C-6b 单独守「`content.length ≤ 40` 是全采样」。**写安全不依赖这个信号**——
  身份闸门的基准读的是 DB 活引用（见 `write-identity` 的 V-1/V-1b）。
- **`null` 与字面量 `"null"` 在采样指纹里同形**：影响仅限显示陈旧，不影响寻址。
  `data-plumbing` 的 P-8 把这条钉成断言而不是留白。
- **`modelReadable` 的 catch 分支**不可达（`getTableData` 自带 try/catch 不会抛），
  属于双重保险，没有能区分它的用例。
- **脏行导致下游写入抛 TypeError**：渲染路径的 `Array.isArray(row)` 守卫使这类行
  在 UI 上不可达，故未改生产代码，也未写成断言。
- **E-5 查看交互**仍是源码顺序检查（绑定事件的相对位置无法在 vm 里真实触发 jQuery）。
  它守的是「函数级提前 return 不得吞掉只读交互绑定」这个具体回归。
- **`patchSnapshotCell` / `saveSnapshot` / `cloneTableData` 的两条兜底分支**尚未进入任何 vm。
- **DB 隔离运行时**（`isolatedRuntime_ACU`）下 `exportTableAsJson` 恒返回全局视图，
  若该模式在 TT 生产启用，闸门复验的对象与 DB 写库解析下标的对象可能不是同一个。
  未确认该模式是否启用，暂记为待查项。
- **虚拟化的真实宿主行为**（TanStack 测量、spacer 重插时机、楼层重建）没有进 vm：
  `tt-virtualization` 用的是按宿主源码（TT 2.3.0 / 2.4.0 两版逐字一致的 `chat-dom-adapter.js` / `bounded-chat-surface.js`）
  归纳出的 MutationRecord 形状，证明的是「前端对这些输入的反应」，不是「宿主一定这样发」。
  真机行为仍需在 TT 上开虚拟化实测。
- **选项归属的三个已知边界**（`options-ownership` 按设计钉住或未覆盖）：
  ① 页面刚加载/刚切聊天时无从得知选项是哪一楼填的，按「属于当前最新楼层」认领；
  ② 数据库这一楼没填选项（隔几楼填一次、填表失败、中途停止生成）时选项就不显示，直到下次选项更新——这是用户定的规则；
  ③ 滑到新回复后若生成在 DB 回退通知（约 1.2s 防抖）之前就结束，回退数据会被当成新回复的选项短暂显示，直到填表完成。
- **「绝不写活引用」目前只有注释约束**，没有可执行守卫。
  `data-plumbing` 的 P-4 已把「`processJsonData` 不改入参」与「rows 与活引用共享行数组」
  钉成断言，将来有人往 `verifyTables` 上写会先看到它失败——但那需要有人先跑测试。

## 数据库更新后

`db-contract` 是唯一跨仓的套件，必须带库路径重跑；`CHANGELOG.md` 里
「数据库更新必 bump」的检查点就是这一步。
