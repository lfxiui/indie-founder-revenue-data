# Indie founder revenue data

Every business and every revenue figure from [BizGut](https://bizgut.usefulmint.com/)'s indie founder records, as two CSV files. Each figure keeps its period, an evidence grade and a link to its public source.

**6 founders, 83 businesses, 267 figures.** Last updated 2026-11-25.

- [Chunxiang](https://bizgut.usefulmint.com/founders/chunxiang/) ([@chunxiangai](https://x.com/chunxiangai))
- [Damon Chen](https://bizgut.usefulmint.com/founders/damon-chen/) ([@damonchen](https://x.com/damonchen))
- [Daniel Nguyen](https://bizgut.usefulmint.com/founders/daniel-nguyen/) ([@daniel_nguyenx](https://x.com/daniel_nguyenx))
- [Marc Lou](https://bizgut.usefulmint.com/founders/marc-lou/) ([@marclou](https://x.com/marclou))
- [Pieter Levels](https://bizgut.usefulmint.com/founders/pieter-levels/) ([@levelsio](https://x.com/levelsio))
- [Yihui](https://bizgut.usefulmint.com/founders/yihui/) ([@yihui_indie](https://x.com/yihui_indie))

Browse the same data as a table: https://bizgut.usefulmint.com/data/

## Files

### `data/businesses.csv`, one row per business

| Column | Meaning |
| --- | --- |
| `founder`, `founder_x_handle` | Founder name and X handle |
| `business` | Business name |
| `status` | `active`, `sold`, `ended` or `unclear` |
| `status_label` | Status as worded on the record |
| `model` | Revenue model, e.g. Subscription, One-time |
| `started`, `ended` | `YYYY` or `YYYY-MM`; empty if unknown or still running |
| `key_value`, `key_unit`, `key_when` | The business's key figure, as published (e.g. `$68K`, `/mo (bio)`, `Nov 2026`); empty if no public figure |
| `key_evidence` | Evidence grade of the key figure (see below) |
| `key_source_url` | Public source of the key figure |
| `bizgut_page` | The BizGut page with every figure and source for this business |

### `data/figures.csv`, one row per figure

| Column | Meaning |
| --- | --- |
| `founder`, `business` | Who and which business |
| `value` | The figure as published, e.g. `$105,000/mo` |
| `metric` | What it measures, with any caveat |
| `period` | Date or period the figure covers |
| `evidence` | Evidence grade |
| `source_url`, `source_title` | The public source |
| `bizgut_page` | The BizGut page for this business |

Values are kept exactly as the source states them (currency, `K`/`M`, ranges, "about"), not converted to numbers, because the wording is part of the claim.

## Evidence grades

| Grade | Meaning |
| --- | --- |
| `verified` | Read from a payment provider through a public listing (e.g. TrustMRR) |
| `official` | Shown on the product's own page or a platform listing |
| `founder` | Stated by the founder; not independently checked |
| `third-party` | Reported by an interviewer or another publication |
| `estimate` | Our calculation from the cited figures |
| `our-read` | Our interpretation of the evidence, not a measured outcome |

How records are researched: https://bizgut.usefulmint.com/method/

## License and credit

[CC BY 4.0](LICENSE). Free to reuse, including commercially. Credit BizGut and link to the `bizgut_page` a figure comes from. Each figure is as reported on its date; check its source before relying on it.

## Corrections

If a figure, date or attribution is wrong, open an issue or email support@usefulmint.com with the public source. The data here is regenerated from BizGut's records, so corrections are made there first.

## 中文说明

BizGut 独立开发者档案里的全部业务和收入数字，整理成两个 CSV 文件。每个数字都保留时间段、证据等级和公开来源链接。按 CC BY 4.0 免费使用，请注明 BizGut 并链接到对应页面。中文版网页：https://bizgut.usefulmint.com/zh-hans/data/
