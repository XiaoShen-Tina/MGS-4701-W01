# Codebook v1.0

**Scope:** BA/DA interview experience posts on Nowcoder and Reddit (2023–2026). Final descriptive analysis focuses on Nowcoder.

## 1. Coding procedure

1. Read **title + text**. Do **not** derive interview skills from `keyword` (a search term).
2. Code `role_match`, `actual_interview`, `usable_detail` using `1 / 0 / U`.
3. Compute `relevance_status`: all three `1` → `include`; **any `0`** → `exclude`; otherwise → `uncertain`.
4. Only for `include`, code the ten skills; multiple `1`s are allowed. For `exclude` and `uncertain`, enter `NA`/blank for skills.
5. Complete process fields only when supported by text. Record a short verbatim `evidence_text`, a reason in `decision_note`, and `text_completeness`.

## 2. Research scope and unit of analysis

- **Original research question:** How do skills and competencies **reported in BA/DA interviews** differ between public posts on Nowcoder and Reddit?
- **Final analytical scope:** Among the selected Nowcoder posts reporting BA/DA interview experiences, which interview topics and question types are most frequently reported, and what evidence is provided of assessments of AI-tool proficiency? The two-platform coding framework is retained for the candidate dataset; the final descriptive analysis uses Nowcoder posts.
- **Unit:** one unique platform **post**, not one question or interview. One post may contain multiple questions, rounds, or interviews; flag mixed interviews in `decision_note` and avoid treating them as multiple independent observations.
- **Platform:** `Reddit` or `Nowcoder`. This records the **source of the post**, **not** the interview country or employer nationality.
- **Study window:** posts published 2023-01-01 through 2026-09-22, as established for the current corpus. `date` is the **post date**, not necessarily the actual interview date.
- **Available source fields:** `keyword`, `title`, `text`, `date`, `url`; keep `record_id`, `platform`, `source_row` for traceability. Preserve platform-specific originals in raw datasets.
- **Main outcomes:** `sql`, `programming`, `statistics`, `machine_learning`, `business_case`, `product_metrics`, `bi_visualization`, `behavioral`, `project_experience`, `ai_tool_assessment`.
- **Supplementary:** `rounds_reported`, `round_count`, `assessment_format`, `role_level`, `company_type`, `text_completeness`. 

## 3. Stage A — Eligibility

| Field | `1` — yes | `0` — no | `U` — uncertain |
|---|---|---|---|
| `role_match` | Clearly an interview for **Business Analyst, Data Analyst, BI Analyst, analytics-focused Product Analyst, or an explicit analytics analyst role** (商业分析/数据分析/风控数据分析等). | Clearly **back-end/software engineer, Data Engineer, ML/LLM algorithm engineer, general Product Manager, game/product operations, general sales strategy, generic management trainee, investment analyst, materials/failure-analysis engineer**, etc., with no distinct target analytics analyst role. | Role not identified, or mixed/blended description cannot separate analyst work from engineering/product/other roles. |
| `actual_interview` | Actual interview/test occurred, described via asked questions, tests, or interview process. Explicit concrete second-hand reports can count; mention source in notes. | Only preparation questions, prospective interviews, job seeking, advice, advertising, hypothetical practice questions, or unrelated industry discussion. | Wording or truncated snippet cannot show whether the assessment actually happened. |
| `usable_detail` | At least **one** concrete question, evaluated skill, assessment format, or round/sequence is stated. | Only “I interviewed” / “interview went well” without usable details, or no actual interview information. | Fragment does not let the coder decide. |

**Derived field:** `relevance_status = include` only if all three equal `1`; `exclude` if any equals `0`; `uncertain` otherwise. Keep `uncertain` out of the main descriptive denominator until resolved.

### Eligibility examples

- **N0082** (美团后端开发岗), **N0195** (百度大模型算法), **N0189** (游戏产品运营), **N0326** (产品经理), **N0294** (商业仕官生) → exclude from the primary BA/DA comparison even though they contain real interviews or business/technical questions.
- **N0116** (数据开发与数据分析混合面经), **N0280** (数据产品实习), **R0135** (multi-role Data Science / Engineering / Analytics discussion) → `role_match = U` unless the analyst interview can be distinctly identified. 
- **N0171** (数据分析), **N0322** (风控数据分析), **N0137** (数据分析实习) → analyst roles, eligible **when** the other two Stage A fields also equal `1`.
- **R0205** (preparing for an upcoming DA interview) → `role_match = 1`, but `actual_interview = 0`, so exclude. Each screening field is coded separately.
- **R0365** (SEC/EDGAR data-quality post) and **R0348** (work-related SaaS analytics case) → actual interview = `0`; a *real-world business case* is not necessarily an *interview case*.
- **N0386** (data-analyst written test on data structures) can be `include` even if none of the ten tracked skill groups is explicitly supported; assign positive skill codes only when supported by the text. Preserve the test description in `evidence_text` and `decision_note`.

## 4. Stage B — Assessment codes

**Only for `include` posts:** `1` = concrete evidence the interviewer assessed the category; `0` = **not reported in readable available text**, not evidence of absence in the whole interview; `U` = evidence is too truncated, ambiguous, or uninterpretable to determine the category. For `exclude` or `uncertain`, skills = `NA`/blank, not zero. More than one skill can be `1` in a single post.

| Skill field | Code `1` when the actual interview explicitly… | Do **not** code `1` merely because… |
|---|---|---|
| `sql` | asked SQL queries, JOIN/window functions or SQL written/live tests | SQL appears in search keyword, resume, or preparation advice |
| `programming` | asked Python/R code, live coding, algorithm implementation, or programming knowledge | candidate uses Python at work, lists it on CV, or studied it; a vague “technical test” alone is insufficient |
| `statistics` | asked probability, inference, hypothesis tests, experimental design, A/B testing, regression | data analysis generally involves numbers; A/B experimentation appears only as everyday work |
| `machine_learning` | asked ML concepts, model choice, training, feature engineering, evaluation, or deep-dived into ML project methodology | author studied ML; ML appears only as job history or project list |
| `business_case` | gave an **interview** business problem to diagnose, prioritize or recommend action: GMV/revenue drop, investment/market choices, business performance | text presents a non-interview industry case or speculative practice exercise |
| `product_metrics` | explicitly assessed retention, conversion, funnels, user growth, product KPIs or metric construction | a vague “build a metric” has no evidence of product/user metrics; GMV alone does not automatically qualify |
| `bi_visualization` | tested Excel, Power BI, Tableau, dashboarding or visualization/data presentation | tools are only on the candidate’s resume or used at work |
| `behavioral` | asked motivation, teamwork, conflict, communication, leadership, behavioral scenarios or relevant situational answers | only “tell me about yourself” with no other behavioral assessment |
| `project_experience` | asked to explain/defend/deep-dive internships, past projects, CV or previously delivered analyses | candidate only describes past work without being questioned |
| `ai_tool_assessment` | asked to use or evaluate ChatGPT/Copilot/LLM/prompting/AI-assisted analytical tools **as an interview assessment** | AI tools are used for interview preparation, general job tasks, industry trends, or ML/LLM training theory (e.g., DPO) without AI-tool-fluency assessment |

### Multiple applicable labels

- **SQL + business scenario** → `sql=1` and `business_case=1` when **both** were actually tested.
- **A/B experiment-design question** → `statistics=1`. Add `business_case=1` only if a substantive business decision case is also posed.
- **ML project deep-dive** (e.g., N0171’s “项目机器学习拷打”) → `machine_learning=1` and `project_experience=1` when both are explicitly supported.
- **GMV/revenue drop** → generally `business_case=1`; `product_metrics=1` only when product/user metrics are explicitly assessed.
- **DPO/multimodal model-training principles** → `machine_learning=1` only for an **eligible analyst-role** actual interview; do not confuse with `ai_tool_assessment`. An LLM-engineer role is excluded at Stage A.
- **R0344**: coding questions the applicant **practiced** but the interview did **not** ask do not count as `programming=1`; explicitly reported assessed SQL/case/behavioral items may count.
- **N0386**: a test may be eligible but not map clearly to the ten existing skill fields. Retain evidence; do not create a new variable merely to assign a `1`.

### Interpretation of missing information

The revised AI-assisted pilot used `U` for both unreported and unclear skills. Under v1.0, these codes are distinguished; any reused pilot record must be recoded from the source text. Skill frequencies refer to the share of included posts explicitly reporting each skill, not the probability that an employer tests it.

## 5. Stage C — Interview process and documentation

| Field | Values and decision rule |
|---|---|
| `rounds_reported` | `1` if a particular interview process explicitly states rounds/sequence (一面/二面, screening → technical, etc.); `0` if the available post gives no such round information; `U` if wording is ambiguous. Multiple unrelated interviews are **not** automatically rounds of one company. |
| `round_count` | Positive integer **only if the total rounds for an identifiable process are explicitly supported**; else **blank**. “二面” alone does not prove there were only two total rounds; question numbers do not count as rounds. “7–8 interviews at several companies” is not a single firm’s round_count. |
| `assessment_format` | Use exactly one: `live coding`, `take-home`, `written test`, `case`, `technical Q&A`, `behavioral`, `multiple`, `not reported`, `unknown`. Use `multiple` only when multiple formats explicitly occur. A data-analyst笔试 can be `written test`; do not call it live coding unless actually live. |
| `role_level` | `internship`, `entry`, `experienced`, `unknown`; only when stated or unmistakably described. |
| `company_type` | State a firm **type** in plain words only if reliably evident from the post; otherwise `unknown`. Do not use `0`/`1` in this field. |
| `text_completeness` | `full` only when full content is reasonably established; `snippet` for visibly cut-off excerpts/search snippets; otherwise `unknown`. An ellipsis is a **flag** that may indicate truncation, not a reliable measure of missing length. |
| `evidence_text` | Quote short *actual source* phrases supporting relevance and every positive skill, using the original wording. |
| `decision_note` | Brief explanation, especially for exclusion, `U`, mixed roles, snippet limitations, or uncategorized tests. |
| `coder_id` | Record the actual coding source. Distinguish AI-assisted, model-generated and independent human labels; retain separate coder IDs when applicable. |
| `codebook_version`, `coding_date` | Record the actual coding version and date.  |
