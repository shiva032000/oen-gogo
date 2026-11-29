# oen-gogo · A股情报每日交付仓库

由自动化管线（小布丁）维护。两个数据通道：

| 通道 | 更新时机 | 用途 |
|---|---|---|
| `morning/staging/<交易日>/` | **全天增量**（采集期每满 200 条/事件即上传，非交易日数据归入下一交易日） | 盘中辅助读取缓冲，**不是正式报告**，按 SPEC_staging 规范读取 |
| `morning/reports/` + `latest.json` | **每个交易日 08:55 正式发布**（封存→对账→ZIP→校验→index→latest） | 正式每日情报包，唯一权威 |

## ChatGPT / 代理读取入口

| 文件 | 用途 |
|---|---|
| [`morning/latest.json`](https://raw.githubusercontent.com/shiva032000/oen-gogo/main/morning/latest.json) | **最新正式报告指针**（唯一入口，其余地址从字段取） |
| [`morning/index.json`](https://raw.githubusercontent.com/shiva032000/oen-gogo/main/morning/index.json) | 历史报告索引（按日期倒序） |
| `morning/staging/<交易日>/staging_index.json` | 盘中增量入口（先读索引→逐片 SHA-256 校验） |
| [`SPEC_interpretation_v1.1.md`](https://raw.githubusercontent.com/shiva032000/oen-gogo/main/SPEC_interpretation_v1.1.md) | 数据解读规范 v1.1（分析前必读；[v1.0](https://raw.githubusercontent.com/shiva032000/oen-gogo/main/SPEC_interpretation_v1.0.md) 保留） |
| [`SPEC_staging_v1.2.md`](https://raw.githubusercontent.com/shiva032000/oen-gogo/main/SPEC_staging_v1.2.md) | staging 盘中读取规范 v1.2（现行；[v1.1](https://raw.githubusercontent.com/shiva032000/oen-gogo/main/SPEC_staging_v1.1.md) / [v1.0](https://raw.githubusercontent.com/shiva032000/oen-gogo/main/SPEC_staging_v1.0.md) 保留） |

## 每日包内容（ZIP 内四文件）

- `morning_news.json` — 四源（新浪/东财/同花顺/金十）原始新闻，不过滤不删减
- `event_index.json` — 事件关联索引（规则引擎生成，无 LLM）
- `morning_brief.md` — 本期概况
- `manifest.json` — 数据范围、数量与 SHA-256 校验信息

## 数据纪律要点

- 数据窗口：上一交易日 08:55 → 当日 08:55（北京时间，timor 交易日历，失败降级周一~五并标注）
- `published_at`（发布）与 `fetch_time`（采集）严格区分；历史 `fetch_time=null` 是真实缺失，不回填
- `source_cross_check`（多来源）≠ 事实已核实；`fact_verification` 恒为 not_verified；传闻永不自动升级为已证实
- 转载（repost）不计独立信源；去重以 news_id 为准；staging 与正式包合并时必须按 id 去重
- staging 事件同一 event_id 以最高 version 为准（tombstone=removed 表示已合并/撤销）
- staging 保留最近 7 个完整自然日 + 下一交易日依赖保护；周末节假日不执行实际删除；清理默认 dry-run
- 本仓库只含每日窗口数据；全库历史归档不在本仓库

## 可靠性保证

- latest.json 只指向经回读 SHA-256 校验一致的文件，且最后更新
- 上传失败不更新索引；历史报告不覆盖；旧日期不覆盖新 latest
- 全部对账通过（分片 id 并集 == 窗口数据全集）才允许更新 latest
