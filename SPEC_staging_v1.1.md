# SPEC_staging — staging 盘中数据读取规范 v1.1

> v1.1（2026-11-30）：修正窗口笔误（00:55→08:55）；明确 staging（全天增量）与 08:55 正式发布的分工；
> 补充七日保留与下一交易日依赖保护规则。v1.0 保留作为历史版本。

适用仓库：shiva032000/oen-gogo
生效日期：2026-11-30
地位：`SPEC_interpretation_v1.1.md` 的补充规范，两者冲突时以 v1.1 与正式报告为准。

---

## 1. staging 的定位

`morning/staging/<交易日>/` 是**传输缓冲与盘中辅助读取通道**，不是正式报告：

- 不出现在 `latest.json`，不作为正式分析的数据依据。
- 正式数据永远以 `morning/latest.json` 指向的报告包（ZIP + cloud/）为准。
- staging 用于盘中（上一份正式报告之后）提前获取增量新闻与事件进展。

## 2. 入口与读取顺序

1. 唯一入口：`morning/staging/<交易日>/staging_index.json`。
   不得猜测分片文件名或按日期目录列举。
2. staging_index 中每个分片记录：`path`、`source`、`seq`、`count`、`sha256`。
3. 按清单逐片下载 `news/<source>_NNN.json`、`events/event_NNN.json`。
4. **逐片校验 SHA-256**：本地重算与清单 `sha256` 不一致的分片必须丢弃重读，不得采用。
5. `staging_index.json` 自身更新于每次分片成功之后；索引与分片可能存在短暂先后差，
   校验失败的片应重新拉取索引后再试。

## 3. 新闻读取规则

- 分片内新闻保留数据库原始字段：`id, source, published_at, text, important, url, raw, fetch_time`
  及追加的 `rowid`（游标定位用）。
- 新闻按新增记录切片，**原则上不可变**；同一新闻 id 只应出现一次。
- 分片与正式报告窗口可能重叠（staging 从上一交易日 08:55 窗口起点开始切片），
  与正式包合并时**必须按 news_id 去重**。
- `published_at` 为发布时间，`fetch_time` 为实际采集时间（可能为 null），不得混用。

## 4. 事件版本规则（核心）

- 事件分片按"新增 + 实质变化"触发（仅 repost 不触发新版本）。
- 每条事件记录携带 `version`（该 event_id 的单调递增版本号）与 `updated_at`。
- **同一 event_id 以最高有效 version 为准**：
  - 判定依据是记录中的 version 字段，不是文件上传时间、分片编号或目录顺序。
  - 低 version 记录只用于追溯历史状态，不用于当前判断。
- `status: "removed"` 的 tombstone 记录表示该 event_id 已因事件合并或撤销而失效；
  取最高 version 后若为 removed，则该事件不应再作为独立事件分析。
- 最终事件索引以 08:55 正式报告（ZIP 内 event_index.json）为准重新生成；
  staging 事件仅供盘中提前读取，可能与最终聚类结果存在差异（规则聚类后续补合并不回写历史分片）。

## 5. 已知限制（如实声明）

- staging 分片在当日首次初始化或重置时可能被同名覆盖（内容字节级替换 + 索引最后更新），
  因此**禁止按文件名长期缓存**，每次读取都必须过 staging_index。
- staging 目录 <交易日D> 覆盖窗口与正式报告 D 完全一致：上一交易日 08:55 → D 08:55（
  交易日按 timor 日历，接口不可达时降级周一~五）。
- 事件合并/撤销 tombstone 机制已实现，但**尚未经真实合并样本实测**，
  现阶段请以正式报告的 event_index 为最终依据。
- staging 保留 7 天，过期目录清理（仅清理已正式发布且无失败队列任务的日期）。

## 6. 禁止事项

- 不得将 staging 数据当作最新正式报告引用。
- 不得跳过逐片 SHA-256 校验。
- 不得用低 version 事件覆盖高 version 事件。
- 不得将 staging 新闻与正式包新闻重复计数（按 id 去重）。
- 不得在 staging 数据缺失时用旧 staging 冒充最新增量。


## 7. 七日保留与依赖保护（清理规则）

- staging 目录保留最近 7 个完整自然日；超过保留期且满足下列全部条件才允许清理：
  1. 该交易日正式报告已发布成功（morning/index.json 中 status=ok）；
  2. 该日期 staging 对账通过（status=ok）；
  3. 队列中无引用该日期的任务；
  4. 清理执行时间在该交易日 09:05 之后（封存、发布、盘前读取均已完成）。
- **下一交易日盘前依赖保护**：上一交易日与当前数据归属交易日的 staging 目录永不清理。
- 周末及节假日不执行实际删除（timor 交易日历判断，接口不可达降级周一~五）。
- 清理默认 dry-run；每次运行生成 cleanup_manifest（候选清单、删除明细、数量、日期），
  真实删除必须显式 --confirm 且逐文件记录。
