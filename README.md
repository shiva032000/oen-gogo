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

## 统一读取顺序（双通道关系）

1. **盘前**（09:00-09:05 后）：读 `morning/latest.json` → 下载正式 ZIP（或 cloud/ 分片），
   建立当日完整数据基准；以 Manifest 的 data_start/data_end 与 news_count 为正式窗口统计口径。
2. **盘中**：读 `morning/staging/<交易日>/staging_index.json` 获取增量；
   新闻按 news_id 与正式基准去重后计入增量；事件按同一 event_id 最高有效 version 处理
   （tombstone=removed 视为已失效）。
3. **盘后**：以当日正式 ZIP 为准复核盘中结论；staging 不作为盘后依据。
4. **历史复盘**：只使用 `morning/index.json` 列出的历史正式 ZIP；staging 已过保留期不参与复盘。

规则：正式 ZIP 建立基准 → staging 提供盘中增量 → 新闻按 ID 去重 → 事件按最高有效 version →
正式窗口统计一律以 Manifest 为准。staging 仅用于盘中增量分析，正式 ZIP 是唯一权威归档。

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
- staging 保留最近 7 个完整自然日 + 下一交易日依赖保护；周末节假日不执行实际删除；
  **清理为永久 dry-run，未经仓库所有者明确批准不得实际删除**
- 本仓库只含每日窗口数据；全库历史归档不在本仓库

## 通道与校验

- **读取通道：Contents API 优先，Raw 备用**（Raw 实测对外间歇超时）。
- **两个通道取得的任何文件都必须重算 SHA-256 并与权威记录比对**（正式包对 manifest/latest
  中记录的 SHA-256；staging 分片对 staging_index 清单中的 SHA-256）。
  不得以 HTTP 200 或文件存在作为通过依据。
- latest.json 只指向经回读 SHA-256 校验一致的文件，且最后更新
- 上传失败不更新索引；历史报告不覆盖；旧日期不覆盖新 latest
- 全部对账通过（分片 id 并集 == 窗口数据全集）才允许更新 latest
