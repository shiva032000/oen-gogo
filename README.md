# oen-gogo · A股情报每日交付仓库

由自动化管线（小布丁）维护。**每个交易日 08:55（北京时间）更新一次**，其余时间只读。

## ChatGPT / 代理读取入口

| 文件 | 用途 |
|---|---|
| [`morning/latest.json`](https://raw.githubusercontent.com/shiva032000/oen-gogo/main/morning/latest.json) | **最新报告指针**（唯一入口，其余地址从字段取） |
| [`morning/index.json`](https://raw.githubusercontent.com/shiva032000/oen-gogo/main/morning/index.json) | 历史报告索引（按日期倒序） |
| `morning/reports/<YYYYMMDD>/ashare_morning_<YYYYMMDD>.zip` | 每日完整情报包 |
| [`SPEC_interpretation_v1.1.md
SPEC_staging_v1.0.md（staging 盘中读取规范，补充 v1.1）`](SPEC_interpretation_v1.1.md
SPEC_staging_v1.0.md（staging 盘中读取规范，补充 v1.1）) | 数据解读规范 v1.1（分析前必读；自动任务优先使用新版本） |

## 每日包内容（ZIP 内四文件）

- `morning_news.json` — 四源（新浪/东财/同花顺/金十）原始新闻，不过滤不删减
- `event_index.json` — 事件关联索引（规则引擎生成，无 LLM）
- `morning_brief.md` — 本期概况
- `manifest.json` — 数据范围、数量与 SHA-256 校验信息

## 数据纪律要点

- 数据窗口：上一交易日 08:55 → 当日 08:55（北京时间）
- `publish_time`（发布）与 `fetch_time`（采集）严格区分；历史 `fetch_time=null` 是真实缺失，不回填
- `source_cross_check`（多来源）≠ 事实已核实；`fact_verification` 恒为 not_verified；传闻永不自动升级为已证实
- 转载（repost）不计独立信源；去重以 news_id 为准
- 本仓库只含每日窗口数据；全库历史归档不在本仓库
- 完整字段定义见 `SPEC_interpretation_v1.0.md`

## 可靠性保证

- latest.json 只指向经回读 SHA-256 校验一致的文件
- 上传失败不更新索引；历史报告不覆盖；旧日期不覆盖新 latest
- 交易窗口按真实上一交易日计算（交易日历，接口失败时降级并标注）
