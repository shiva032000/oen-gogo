# SPEC_staging — staging 盘中数据读取规范 v1.2

> v1.2（2026-11-30）：新增 staging 超集与正式窗口统计口径（§3）；快照一致性保护（§5）；
> 读取通道优先级与校验要求（§6）；test_override 与测试数据区分（§7）；清理策略更新为
> 永久 dry-run、未经明确批准不得实际删除（§8）；补充未实现/未验证能力清单（§9）。
> v1.1（修正窗口笔误、双通道分工、依赖保护）与 v1.0 保留作为历史版本。

适用仓库：shiva032000/oen-gogo
生效日期：2026-11-30
地位：`SPEC_interpretation_v1.1.md` 的补充规范，两者冲突时以 v1.1 与正式报告为准。

---

## 1. staging 的定位

`morning/staging/<交易日>/` 是**传输缓冲与盘中辅助读取通道**，不是正式报告：

- 不出现在 `latest.json`，不作为正式分析的数据依据。
- **正式 ZIP（`morning/latest.json` 指向的报告包）是唯一权威归档**；staging 仅用于盘中增量分析。
- staging 覆盖窗口与正式报告 D 完全一致：上一交易日 08:55 → D 08:55
  （timor 交易日历，接口不可达降级周一~五）；非交易日采集数据统一归入下一交易日目录。
- **staging 允许包含窗口起点前的少量历史记录**（游标按入库顺序切片，属超集，设计内行为）；
  但**正式窗口内（上一交易日 08:55 → D 08:55）的数据必须完整无缺失**（封存对账强制校验）；
  **正式报告统计一律以 Manifest 为准**，不得以 staging 条数作为窗口统计。

## 2. 入口与读取顺序

1. 唯一入口：`morning/staging/<交易日>/staging_index.json`。不得猜测分片文件名。
2. 索引字段（与实际程序一致）：顶层 `staging_date / updated_at / shard_size(200) /
   news_total / news_piece_count / event_piece_count / pieces`；
   `pieces.news[]` 每片 `path, source, seq, sha256, count`；
   `pieces.events[]` 每片 `path, seq, sha256, count`（事件分片无 source 维度）。
3. 按清单逐片下载 `news/<source>_NNN.json`、`events/event_NNN.json`。
4. **逐片校验 SHA-256**：本地重算与清单 `sha256` 不一致的分片必须丢弃重读。
5. 索引更新于每次分片成功之后，与远端分片可能存在短暂先后差；校验失败应重新拉取索引再试。

## 3. 新闻读取规则与统计口径（超集 vs 正式窗口）

- 分片内新闻保留数据库原始字段：`id, source, published_at, text, important, url, raw,
  fetch_time` 及追加的 `rowid`（游标定位用）。
- **staging 是窗口数据的超集**：允许包含窗口起点前的少量历史记录（游标按入库顺序切片），
  但正式窗口内数据必须完整（封存对账强制校验缺失）。staging 条数 ≠ 正式窗口条数，
  两者不得混用。
- **正式窗口统计口径**：以正式 ZIP 的 manifest 为准（数据窗口 = 上一交易日 08:55 → 当日 08:55）；
  盘中估算时以 `published_at ∈ [上一交易日 08:55, 当前)` 并按 news_id 去重后计数。
- 与正式包合并时**必须按 news_id 去重**；staging 内同一 news_id 理论上只出现一次，
  若发现重复以分片 seq 更小者为准并如实记录（视为异常，不静默合并）。
- `published_at`（发布）与 `fetch_time`（采集，可能为 null）不得混用。

## 4. 事件版本规则（保留 v1.1 全部规则）

- 事件分片按「新增 + 实质变化」触发（仅 repost 不触发新版本）。
- 每条事件记录携带数据库事件表全部原始字段 + `version`（单调递增）+ `updated_at` +
  `related_news[]`（news_id, relation）。
- **同一 event_id 以最高有效 version 为准**；判定依据是 version 字段本身，
  不是文件上传时间、分片编号或目录顺序。不同版本是历史状态，不是重复数据，**不得当重复删除**。
- `status: "removed"` 的 tombstone 表示该 event_id 已因事件合并/撤销失效；
  最高 version 为 removed 时不得再作为独立事件分析。
- **tombstone 机制尚未经真实合并样本实测**（见 §9），现阶段以正式报告 event_index 为最终依据。
- **§5 快照读取规则（snapshot_id）为读取端约定，尚未在真实读取端实测验证**（见 §9）。
- 最终事件索引以 08:55 正式报告为准重新生成；staging 事件仅供盘中提前读取。

## 5. 盘中读取快照一致性保护

staging 在读取期间持续更新，为避免「混合版本快照」：

1. 读取开始时**先记录 staging_index 的 `updated_at`，并计算该索引文件自身的 SHA-256
   作为本次快照标识（snapshot_id）**，以该时刻索引为本次快照清单。
2. 全部分片按该清单下载并校验 SHA-256；中途某片校验失败时**先重新拉取索引，
   若索引 SHA-256（即 snapshot_id）已变化，说明索引在读取期间被更新——
   丢弃本次快照，以新索引重新完整读取**，不得拼新旧两版。
3. 一次分析只允许绑定一个 snapshot_id；分析输出应记录所用 snapshot_id 以便复现；
   跨快照的数据不得混合计算增量。
4. 新闻增量判断以本次快照与上次快照的 news_id 集合差为准（配合按 id 去重）。

## 6. 读取通道优先级与校验

- **优先通道：GitHub Contents API**（`https://api.github.com/repos/shiva032000/oen-gogo/contents/<path>`，
  带 token 或匿名；JSON 响应 `content` 为 base64）。
- **备用通道：Raw**（`https://raw.githubusercontent.com/...`），实测对外间歇超时，失败后重试或转 API。
- 无论走哪个通道，**必须对实际取得的字节重算 SHA-256**并与 staging_index 清单比对；
  不得以 HTTP 200 或文件存在作为通过依据。
- API 通道注意：`git/trees` 类元数据接口不在 `/contents/` 前缀下；
  偶发瞬时 400（"malformed request"）重试即可，非内容问题。

## 7. test_override 与测试数据区分

- `morning_brief.py` 存在 `--test` 开发模式：**仅当显式传入 4 个参数时触发**，
  此时 manifest `trading_day_source` 标记为 `test_override`。
- 生产调度器调用不带参数，永远走真实交易日历（`calendar_api` 或降级 `weekday_fallback`）。
- **任何 manifest 或报告中出现 `test_override` 的数据都是测试产物，不得冒充正式生产报告**，
  不得进入正式分析或交付。
- 真实交易日报告的判断标准：`trading_day_source ∈ {calendar_api, weekday_fallback}`，
  且 `data_start/data_end` 与上一交易日 08:55 → 当日 08:55 吻合。

## 8. 七日清理规则（更新：永久 dry-run）

- staging 目录保留最近 7 个完整自然日；超期且全部满足下列条件才构成候选：
  1. 正式报告发布成功（morning/index.json 中 status=ok）；
  2. 该日期 staging 对账通过（status=ok）；
  3. 队列中无引用该日期的任务；
  4. 清理执行时间在该交易日 09:05 之后（封存、发布、盘前读取均已完成）。
- **下一交易日盘前依赖保护**：上一交易日与当前数据归属交易日的 staging 目录永不清理。
- 周末及节假日不执行实际删除（timor 判断，不可达降级周一~五）。
- **当前策略：清理脚本永久 dry-run，未经仓库所有者明确批准不得实际删除任何文件**；
  每次运行生成 cleanup_manifest（候选、数量、日期），供人工复核。
- 保留期按自然日独立计算，与交易日历互为双保险，避免非交易日误删仍在使用的数据。

## 9. 未实现 / 未验证能力清单（如实声明）

- **事件 tombstone（合并/撤销）**：机制已实现，但规则引擎尚未产生真实合并样本，
  未实测；当前以正式报告 event_index 为最终依据。
- **清理真实删除**：从未执行过实际删除（永久 dry-run）；DELETE 路径未经真实验证。
- **事件多版本并发**：尚未出现同一 event_id 多版本的真实样本，版本链合并逻辑未经实测。
- **快照一致性**：§5 规则为读取方约定，读取端（ChatGPT 自动任务）尚未实际执行验证。
- **Raw 通道稳定性**：对外间歇超时为实测结论；API 通道 400 瞬时错误为实测结论，
  两者均以重试应对，无自动告警。

## 10. 禁止事项

- 不得将 staging 数据当作最新正式报告引用；正式 ZIP 是唯一权威归档。
- 不得跳过逐片 SHA-256 校验。
- 不得用低 version 事件覆盖高 version 事件；不得将多版本事件当重复数据删除。
- 不得将 staging 新闻与正式包新闻重复计数（按 id 去重；正式统计以 manifest 口径为准）。
- 不得在 staging 数据缺失时用旧 staging 冒充最新增量。
- 不得将含 `test_override` 的测试产物当作正式生产报告。
- 未经明确批准不得执行任何实际删除。
