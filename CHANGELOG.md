# Changelog

## 2.22.0 — 2026-12-02

- 学术版采用常用高校求职栏目，分开研究方向、论文和研究贡献，明确资助项目身份、教学职责及外部可理解的名称。
- 统一论文方括号标签、圆括号投稿状态、指标证据要求及发送文件命名。
- 更新两页学术模板：10.5 pt正文、9.5 pt辅助文字、浅灰蓝栏目底色与左竖线、统一页脚及标签/状态整块换行；同步导出与实际PDF验收要求。

## 2.21.3 — 2026-11-29

- 搜岗按可投岗位表和投递进度表逐岗排重，同一公司的不同职位分别核查。检索过程材料仅在本轮使用。

## 2.21.2 — 2026-11-29

- 投递版按岗位核心能力确定证据、排序与篇幅，以易读叙事呈现个人判断及结果；精简空泛总结和方法数字堆砌。
- 补充结果解释的证据边界，首次交付前默认执行岗位面试官视角审查并直接修正、同步导出。

## 2.21.1 — 2026-11-26

- Offer 对比看板的月度金额使用 k（千元），年度及一次性金额使用 w（万元）；同步输入、汇总、明细与图表，保留金额精度与频次切换时的实际金额。

## 2.21.0 — 2026-11-13

- 整理规则与工作流职责，统一项目标题、栏目归属、叙事与验收标准。
- 产业模板和公开示例共用版式；学术模板项目采用相同标题层级。公开示例按虚构档案核对贡献、技能与成果。
- 增加模板与示例结构检查，并经独立 JD 制作测试；修复紧邻页眉元素导出纯文本时的联系方式粘连。

## 2.20.3 — 2026-11-13

- 明确项目标题的主副层级：加粗主标题，常规字重副标题/背景，竖线后列角色；与模板结构一致。

## 2.20.2 — 2026-11-13

- 分别选择叙事参照与经实际页面核对的版式基线，先完成主项目叙事，再按基线排版及实测调整。
- 明确研究访问的栏目归属和技能/实践分栏；以正文证据审查主项目逻辑，并与基线对照验收最终页面。

## 2.20.1 — 2026-11-13

- 已确认的叙事、排版与验收标准统一由技能维护，在任意工作区直接生效。
- 补齐单栏、细分隔线、跨学科方法迁移与照片配置规则；工作流直接读取技能规则，历史定稿从已有材料按需选择。

## 2.20.0 — 2026-11-13

- 投递版以当前 JD 决定选材、叙事、排序和篇幅，读取工作区偏好并按具体优点参考历史定稿。
- 将问题、方法判断、个人贡献、成果与应用价值融入项目叙事，统一短标题、代表作和技能呈现。
- 首次交付前完成内容审阅、实际 PDF 视觉验收及导出一致性检查；同步更新模板、公开样例与局部编辑流程。

## 2.19.6 — 2026-11-13

- 更新看板时全面核对当前名称、过时备注、后续行动及关联资料，以已确认信息原位替换旧说法。
- 同步目录、文件名、简历导出及链接，保留原始证据、稳定标识和状态发生时间，并在交付前核验跨表一致性。

## 2.19.5 — 2026-11-13

- Offer 阶段（含已获录用意向）持续保留在投递记录，自动恢复历史归档并计入已获 Offer。
- 投递统计精简为四项，保留停留提醒及原有停留起点。

## 2.19.4 — 2026-11-10

- Offer 阶段主动回查已有复盘与转写，收到新增消息、文件或员工反馈时同轮补齐对比表。
- 追问前先提取已有答案，按可见比较项写回并核验，保留信息来源与未决条件。

## 2.19.3 — 2026-11-10

- Offer 金额展示与输入统一为 k（千元），覆盖图表、明细、扣除与缴费；保持元存储和分精度。

## 2.19.2 — 2026-11-10

- 对比表精简为 22 行输入，完整展开并随页面滚动。
- 入职日期支持到日，兼容既有月份记录及月度薪酬计算。
- 移除报价口径、个人取舍、历史管理及研究说明界面和附属页面。

## 2.19.1 — 2026-11-10

- Offer 看板合并相近维度，收入及缴费条件集中录入，兼容已有数据与证据。
- 薪酬分析改为收入构成、逐月现金流、跨机会比较图；简化主指标与录入条件。
- 更新页面视觉、空值显示与合并编辑回归检查。


## 2.19.0 (2026-11-10)

- Consolidate Offer inputs into one complete editable comparison table; remove duplicate summary/detail views and per-field metadata forms.
- Keep automatic shared salary totals, independent pay analysis, missing-value filtering and compatible historical data.


## 2.18.0 (2026-11-10)

- Add a local Offer comparison board with shared dimensions, evidence fields, manual edits, quote history, hypothetical scenarios, and conflict-preserving JSON synchronization.
- Add mainland resident wage estimates: monthly cumulative withholding, annual settlement, payment-year bonus treatment, separate contribution bases and policy periods, and missing-value gates.
- Route Offer-stage records through agent intent and immutable tracker IDs. Add source research, negotiation checks, original reusable templates, and calculation/merge/render tests.

## 2.17.0 (2026-10-12)

- Tracker: progress column reduced to the mutually exclusive, exhaustive set `待投递` / `已投递` / `笔试中` / `测评中` / `评估中` / `面试中` / `Offer` / `已结束` / `暂缓`.
- Tracker: legacy `拒绝` / `放弃` / `流程终止` semantics converge on `已结束`; interview rounds stay in notes; legacy values load through aliases.

## 2.16.1 (2026-10-01)

- Tracker: dwell / warn / auto-archive count **business days** (Mon–Fri − CN statutory holidays + makeup workdays; 2025–2026 国办发明电 baked in)

## 2.16.0 (2026-09-07)

- Tracker template: reverse-port from career-workspace — archive panel, dwell badges (7d warn / 10d auto-archive), note + JD hover bubbles (stacking fix), `statusSince` / `jdText` / `archived*`, id+key merge + `removedRecord*` cull, export operation log
- Job-match board: sort by time (`date-desc` / `date-asc`); optional JOBS `added_at` / `official_href`; TRACKS customization note
- Offer / job-match docs: field tables + auto-archive / sync behavior aligned with templates
- README: tracker checklist covers dwell / archive / note bubbles

## 2.15.0 (2026-09-07)

- Interview: **Mode · debrief** — 实战面试后落盘单岗复盘（岗目录 `interview-rN-YYYYMMDD.md`，只记问答与当场反馈）+ 跨岗 **暴露台账**（`offers/interview-exposure-ledger.md`：暴露点 → 补齐方向）
- Interview: 对话内掌握度复盘（Mode · review）与落盘复盘分离；复盘/表现不写进经历档案
- Offer: 进度表 `note` 可挂复盘与台账路径；一面结束无过关证据不升轮次
- Templates: `interview-exposure-ledger.md`、`interview-debrief.example.md`
- ROUTER / SKILL / README: 路由与人类 prompt「面试复盘 / 暴露台账」

## 2.14.0 (2026-09-02)

- Job-match / Offer: **第三方平台求职路径** — 入库默认 `待确认`；第一步为平台沟通/打招呼（非发简历）；已打招呼 → `待投递`；不匹配/放弃 → `归档`；交流后发简历 → 投递进度表
- Resume: 第三方岗投递版定稿留可投表，实投后再联动进度表（打招呼 ≠ 已投递）

## 2.13.0 (2026-09-02)

- Job-match: **多渠道实搜** — 官网与 Boss/猎聘/智联等第三方信息源地位相同；官源交叉核验改为可选（非入库门槛）
- Job-match: recommend **boss-agent MCP** (boss-agent-cli) for Boss/Zhilian search + `detail`; browser fallback for Liepin, CAPTCHA, or missing MCP
- Job-match: **投递通道** — 无官网时平台沟通/打招呼为主通道；搜到不自动打招呼；`ready` 后再投递
- Offer: third-party apply notes (`Boss 已打招呼` / `猎聘已投递`); `jdUrl` = platform JD when no portal
- Template/README: board copy — JD detail URL required (official or third-party), not official-only

## 2.12.1 (2026-09-02)

- Plain-text export: keep inline HTML (`span` / `a` / `strong` / `em`) on the same line as surrounding sentence text
- Job-match: third-party posts require official-channel lookup before入库; salary/channel notes go in `why` (no extra board column); reorganized `job-match.md`

## 2.12.0 (2026-08-30)

- Job-match board v3: category workflow (`pending` / `ready` / `backup` / `archived`); stats by category; row category dropdown + filters/sort
- Browser state `resume-ssot-job-match-state-v3` (`deleted` + `categories`); export `job-match-state.json`; Agent sync path documented
- Template `job-match-board.html` upgraded to v3 shell; legacy dismissed/state keys auto-migrate

## 2.11.0 (2026-08-30)

- Job-match: `offers/_scratch/search-ledger.json` for company dedup (slug / last_searched_at / last_result / watch?)
- Brainstorm must skip ledger slugs unless watch or user re-search; match + audit must update ledger

## 2.10.2 (2026-08-28)

- New workflow `candidate-profile.md`: skills/job preferences from SSOT + applied jobs → `offers/candidate-profile.json`
- Job-match step 0: refresh candidate profile before expand/search (default)
- Audit axes from profile (physio-affective / human eval / data loop vs train infra)

## 2.10.1 (2026-08-27)

- Job-match step 3: audit for **interview-screen fit** (LLM reads JD requirements + user standards), not keyword/story relevance; no rigid drop checklist

## 2.10.0 (2026-08-27)

- Privacy: real layout reference lives in the career workspace (e.g. `_private/`), not the skill package; public golden is `fixtures/example-*` only
- Tracker: seed/`updatedAt` merge wins over stale browser cache; storage key `resume-ssot-application-tracker-v1` (legacy key migrated once)
- Mode · jd: mandatory short claim audit; pending metrics stay out of final bullets; delivery includes 2–3 grill questions
- Job-match default: 3–5 `priority:1` companies per round; curated board, no fill quota
- Human docs: unified term **经历档案** / career archive; install failure uses path table (no agent doc links)
- Example resume: lower metric density for credible demo
- CI: starter top-level keys + `schema_version` aligned with example fixture
- ROUTER: minimal day path + when-to-load references

## 2.9.1 (2026-08-27)

- Experience packaging / HR pitch live in `workflows/resume.md` (Mode · pitch) + `rules/resume.md` / `rules/core.md`
- Interview workflow cross-links resume pitch/rules

## 2.9.0 (2026-08-27)

- Integrate interview predict/grill/review (`agent/workflows/interview.md`); claim-evidence ledger + business-analysis references
- Packaging / HR pitch → `resume` Mode · pitch in 2.9.1

## 2.8.0 (2026-08-27)

- Integrate **offer / application tracker** workflow (`agent/workflows/offer.md`); templates for tracker + overview SVG; optional email-monitoring reference
- Board linkage: **Agent-only** on tailored-resume finalize / confirmed apply — upsert tracker, remove from open-roles `JOBS` (no browser “move to tracker” button)
- Open-roles board UI: browser **delete** (+ export/restore dismissed ids); nav link to tracker
- Template rules for Agent upsert of `initialRecords` and pruning applied roles from job-match `JOBS`

## 2.7.0 (2026-08-27)

- Add **job-match** workflow: brainstorm → per-company official career-site search → audit into board
- Agent docs: `agent/workflows/job-match.md`; ROUTER / SKILL routes; DESIGN layer note
- Template: `templates/job-match-board.html`; optional `job_match` block in `config.example.json`
- README: prompt for refreshing the open-roles board

## 2.6.4 (2026-08-25)

- Sync `templates/resume-industry.html` CSS/layout with local industry reference (section hierarchy, spacing, contact/link styles)
- Agent docs: project bullet skeleton (`针对…` / `为…`); optional local-only reference paths
- **Local-only** (`.gitignore`, never commit / never GitHub Pages / never public demo): `fixtures/reference-industry-resume.html`, `reference-ssot.json`, `reference-photo.jpg` — public demo remains fictional `example-resume.html` only

## 2.6.3 (2026-08-22)

- README.en.md: full accurate translation of README.md
- Remove QUICKSTART.md (content lives in README)

## 2.6.2 (2026-08-22)

- README badges: MIT License, GitHub stars, language switch (README.en.md)

## 2.6.1 (2026-08-22)

- README header: replace shield badges with plain preview and install links

## 2.6.0 (2026-08-22)

- Rewrite README as beginner-friendly human entry: lifecycle flow, deliverables table, install verify step
- Support Cursor, Claude Code, and Codex; replace job-posting jargon with plain Chinese

## 2.5.2 (2026-08-22)

- README preview links point to GitHub Pages rendered HTML; add `.nojekyll` for stable static hosting

## 2.5.1 (2026-08-22)

- Expand fictional example resume to full industry-reserve depth (education, skills, projects, publications, other)
- Match example-ssot.json to the HTML fixture
- Copyright and acknowledgements under BAK262

## 2.5.0 (2026-08-22)

Public release of **resume-ssot**: SSOT-first Agent Skill for career archives and JD-tailored resumes (HTML / PDF / plain text).

- Single-page README with install/use prompts
- Fictional fixture `example-resume.html` and `example-ssot.json`
- Agent kit under `agent/`; PDF/export scripts; CI smoke tests
- Acknowledgements for [resume-master](https://github.com/wangyafu/resume-skills) and [ASu Resume Skills](https://github.com/Claycui828/ASu-resume-skills)
