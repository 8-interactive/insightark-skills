---
name: insightark-ma-automation
description: Create draft Marketing Automation procedures, copy or update existing ones, then publish, pause, inspect status, and manually trigger via InsightArk MCP (developer session, org owner/admin). Validate the payload before create, except when it is content read from an existing journey, which goes directly to create. Do not preset or guess any customer business field; ask until all required inputs are explicit. Canonical graph/message shapes follow marketing-automation-front-end (submodule), not ad-hoc JSON. Create alone does not publish.
when_to_use: When a user needs to manage MA journeys (including copying, translating or changing an existing one) or enqueue a manual API trigger for a customer via InsightArk MCP.
allowed-mcp: true
---

# Skill: insightark-ma-automation

**Customer language:** This workflow operates Console **自動旅程** (internal: MA / marketing automation). Prefer 自動旅程 in customer-facing speech; MCP tool ids remain `ma_*`. Synonym routing for customer utterances lives under `insightark-universal-workflow` → `## Synonym routing`.

**Prerequisite:** Read `skills/insightark-universal-workflow/SKILL.md` before operational work or domain references.

This skill uses the InsightArk MCP server. Authentication is managed by your host through MCP OAuth (Connect / Authenticate). Every org-scoped tool requires an `orgId` argument. Write operations need explicit user confirmation before calling.

## MCP Tools

- `ma_template_list` — list agent-ready MA templates for an organization (requires `orgId`; optional `intent`, `platform`, `includeUnavailable`)
- `ma_template_get` — retrieve one available agent-ready template metadata + skeleton (requires `orgId`, `templateId`); **runtime source of truth** for catalog-backed creation
- `ma_procedure_list` — list marketing automation procedures (requires `orgId`; optional `name`, `skip`, `limit`)
- `ma_procedure_get` — get procedure status summary (requires `orgId`, `procedureId`). With `includeContent: true` it also returns `content` (the full journey in the `ma_procedure_create` payload shape) and `capabilities` (whether create, duplicate and update accept it, and why not)
- `ma_procedure_validate` — validate a journey definition without persisting (requires `orgId`, `payload`)
- `ma_procedure_create` — create a **draft** procedure (requires `orgId`, `payload`); does **not** publish
- `ma_procedure_duplicate` — copy an existing procedure on the server into a new **draft** (requires `orgId`, `procedureId`; optional `name`, `startTime`, `endTime`)
- `ma_procedure_update` — update an existing procedure (requires `orgId`, `procedureId`, `expectedUpdatedAt`, and at least one change). A published procedure changes **immediately**; after the start only `limits.message` can change
- `ma_procedure_publish` — **publish** a draft (leaves editing; requires `orgId`, `procedureId`). May become `progress`, `scheduled`, or `pausing`. Does **not** wait for `startTime`.
- `ma_procedure_pause` — pause or resume a procedure (requires `orgId`, `procedureId`; optional `action`: `pause` | `resume`)
- `ma_procedure_trigger` — manually trigger a procedure for a customer (requires `orgId`, `procedureId`, `customerId`)
- `crm_custom_field_list` — check whether the organization's custom customer fields (自訂欄位) are enabled and list each field's `id`, `name`, `type` (requires `orgId`). Read-only; needed before a `customFieldDate` trigger.

### Procedure lifecycle (create vs publish vs time)

Status after create/publish is **derived** from `enabled`, `pausing`, `editing`, and the `startTime`/`endTime` window (same as Studio).

| Step | Tool / event | Meaning |
|------|----------------|---------|
| Draft | `ma_procedure_create` | Saved with `editing`; status `editing`; **not** accepting triggers |
| Publish | `ma_procedure_publish` | Leaves editing (Studio publish). Typical statuses: `progress`, `scheduled` (before `startTime`), or `pausing` (e.g. active-journey quota). Also possible: `terminated` if `enabled` is false; `done` if already past `endTime` |
| Schedule window | wall clock | After publish, when now ≥ `startTime` (and before `endTime`, not paused/disabled), status is `progress` — **no second publish** |
| Pause / resume | `ma_procedure_pause` | Only tool that toggles pause |

### Existing journeys (copy, translate, update)

When the customer refers to a journey that already exists, follow [`references/existing-journeys.md`](references/existing-journeys.md): read it with `ma_procedure_get` and `includeContent: true`, act on `capabilities`, confirm, then create, copy or update. That file also holds the customer wording for journeys that cannot be handled.

**Existing-journey exception:** a payload based on `content` read from an existing journey is neither catalog-backed nor blank-canvas. Skip template discovery and do **not** call `ma_procedure_validate` before `ma_procedure_create`; create runs the same checks and stores nothing when they fail. Approval before create and again before publish still applies. Such `content` is a Studio export: edit it instead of starting from a fixture, and keep its `templateType`, node ids, `messages[].template` and button ids.

### Catalog source of truth

Catalog-backed authoring uses `ma_template_list` → `ma_template_get`. Packaged files under `references/fixtures/` are documentation / golden / drift copies only — **do not** clone catalog fixtures as the runtime source of truth (blank-canvas recipes below may use packaged skeletons as structural references).

### Catalog template discovery (required for catalog-backed creation)

For **every** catalog template (including capability-neutral LINE archetypes), resolve the confirmed `orgId`, then:

1. Call `ma_template_list` (default = available only). Use `includeUnavailable: true` only when explaining upgrade/conditional options.
2. Select an **available** entry; disclose its `templateId` + `version` to the customer.
3. Call `ma_template_get` for that id; replace every `requiredInputs` / `<REQUIRED_FROM_CUSTOMER…>` value.
4. Show the final business-field summary, get approval, `ma_procedure_validate`, then confirm again before `ma_procedure_create` (draft). Publish only via `ma_procedure_publish` after separate approval.

**Blank canvas:** use when the customer explicitly chooses blank-canvas authoring, **or** when discovery shows no agent-ready catalog template that covers the required trigger/action/judgment combination. In the catalog-gap case, state the gap in customer language, get acknowledgment, then proceed blank-canvas with the normal checklist → validate → create-draft → optional publish flow.

**Do not** infer GA4 / EC / sticker / channel entitlement from the user description, a static fixture, a configured GA4 domain alone, or Console template names. Relay discovery unavailableReasons in customer language (feature_not_enabled includes featureKey such as ma_sticker).

**Namespaces (never conflate):**

| Id | Meaning |
|----|---------|
| Catalog `templateId` | Server catalog entry only (e.g. `line-tag-follow-up`) |
| Payload root `templateType` | Studio procedure wiring. Catalog-backed: already set on the `ma_template_get` skeleton from `defaultRootTemplateType` — **consume it; do not ask the customer**. Blank canvas: set `authoringSource: "blank-canvas"` and omit → server defaults to `all`. |
| `messages[].template` / message `templateType` | Message wiring ids / card types |

Never copy catalog `templateId` or `consoleKey` into root `templateType`. Never ask the customer to name root `templateType` unless they request API/schema detail.

### Locate journeys by customer-provided name

Customers usually refer to **`name`**, not **`procedureId`**. For query status / publish / pause / resume / trigger when only the **旅程名稱** is known, resolve `procedureId` via `ma_procedure_list` (optionally filtering by `name`), confirm the chosen procedure with the user, then invoke the id-scoped tools above. Continue `ma_procedure_list` while `page.hasMore` is true with `skip = page.skip + page.limit`. Pagination fields live under `page`, not at the top level.

## Hard rules: no presetting business fields

- **Before the customer states each item explicitly**, do not fill, guess, or substitute "usual defaults" for any **business- or behavior-related** field (e.g. do not silent-pick invented schedule bounds, `limits`, platform, trigger rules, message copy, `oos`).
- **Procedure root `templateType`:** wiring only. Catalog-backed journeys keep the concrete value from `ma_template_get` (materialized from catalog `defaultRootTemplateType`) and SHOULD send `authoringSource: "catalog"` (or omit the marker while keeping the concrete type). Blank-canvas journeys MUST set `authoringSource: "blank-canvas"` when omitting root `templateType` (server applies `all`). **Do not** ask the customer to choose this field in normal flows; disclose it only if they request API/schema detail. Separate from **message node** `messages[].templateType` (e.g. `card`, `imagemap`).
- **Ask and complete the checklist first**, then assemble JSON, then apply the Rich Preview Gate for any rich/quick-reply steps, then `ma_procedure_validate`, then `ma_procedure_create` (the **existing-journey exception** above skips `ma_procedure_validate`). If anything is missing, stay in Q&A: list **what is still missing** and ask with minimal follow-ups.
- Only after the customer has confirmed the overall behavior may you add **non-semantic structure placeholders** (e.g. node `id`, canvas `position`, edge `source` / `target`), and label them as wiring-only in your explanation; **do not** use structure to skip unanswered business choices.
- **Node / end ids MUST NOT contain `_`.** Use Console-style alphanumeric ids (e.g. `s1`, `t1`, `m1`, `e1`, or 10-char ids like `I9xZ0RZwne`). Analytics units are `${procedureId}_${stepId}`; underscored node ids break detail analytics. Button field ids such as `` `${template}_elements.0.buttons.0` `` are exempt (Studio contract). If a payload still uses `_` in node ids, validate/create remaps them server-side — prefer authoring safe ids yourself.
- Body `orgId` and journey content still require customer confirmation even when org context is known from session.
- Before calling `validate` or `create`, show the final payload in a compact field table and get explicit customer approval for every business field.

### Note: Facebook / Instagram 24-hour window

Facebook and Instagram journeys can only message customers who messaged within the last 24 hours. Message tags no longer extend this, so do not ask the customer about a tag and do not send `fbTag`; a real tag is rejected. When a step waits, or the trigger is not a customer message (a tag, a birthday, a custom date), say that customers outside the window will not receive that message.

### Note: "dormancy / sleep" wording

If the customer says "dormancy" or "sleep," clarify whether they mean **OOS / off-hours (`oos`)**, **per-step delay (`waitTime` or similar)**, or another rule before mapping to fields.

### Note: `oos` must always carry the full window

`oos` is **never** a partial object. Whenever you send an object it MUST contain all four fields — `enabled`, `hour`, `minute`, `duration` — **even when `enabled` is `false`**; validate rejects a partial object (`error/ma-payload-invalid-oos-window`). If the customer does not author off-hours at all, either send the standard closed window `{ "enabled": false, "hour": 22, "minute": 0, "duration": 43200 }` or send `oos: null` and let the server apply that same default.

`hour` / `minute` are **integers** (`0–23` / `0–59`), not an `"HH:mm"` string, and `duration` is the window **length in seconds**, not an end time. Collecting off-hours from the customer as `hh:mm ~ hh:mm` is fine — convert before building the payload:

- `hour` = start `HH`, `minute` = start `mm`
- `duration` = (end − start) in seconds; if end is on the next day, add `86400`
- e.g. `22:00 ~ 10:00` → `{ "enabled": true, "hour": 22, "minute": 0, "duration": 43200 }`

## Pre-create checklist (customer must confirm all rows)

**Do not** call `ma_procedure_validate` or `ma_procedure_create` until **every** row below is explicitly agreed with the customer.

For a journey based on `content` read from an existing journey, values already in that content count as answered once the customer approves the summary that shows them; ask only about values the customer wants to change, values a check rejects, and the new 旅程期間. That route goes to `ma_procedure_create` without `ma_procedure_validate`.

| Area | Customer must provide |
|------|------------------------|
| Organization | Target `orgId` (must be manageable by the current session). |
| Journey name | `name`. |
| Platform (發送平台) | `platform` — **必填**，只能是全小寫的 `line`、`facebook`、`instagram`、`whatsapp`、`livechat` 其中之一（`all`、`messenger`、`LINE` 都會被拒）；由客戶指定。LiveChat 旅程只支援生日與自訂日期欄位兩種觸發。 |
| Schedule (旅程期間) | `startTime`, `endTime` — **必填**；ISO 8601 **含時區**。`startTime` must be **now or later** (do not use a past clock such as “today 00:00” if that instant has already passed). 客戶時間語言成為旅程邊界 instant 時，依 `skills/insightark-universal-workflow/references/timezone-policy.md`：未指定時區 → Asia/Taipei（`+08:00`）；客戶有指定時區／`Z`／offset → 照客戶。**日期-only**（如「7/1～7/31」）不得自動補起訖時分 — 必須先問並確認邊界（例如台北時間 `07/01 00:00:00+08:00` 至 `07/31 23:59:59+08:00`）後才能 validate/create。不得用「預設區間」臆測客戶未給的日期或時分。確認表須含 **客戶意圖** 與 **MCP 輸入**（並可註明系統可能保存的等價 UTC）。 |
| Quotas (訊息則數 / 旅程次數) | 兩項都須由客戶明確選擇，且「不限」是合法答案：先用客戶聽得懂的話說明各自控制什麼（訊息則數＝整個旅程可發的付費訊息總量，只適用 LINE；旅程次數＝同一位顧客可進入旅程幾次），再請客戶在「設定上限」與「不限」之間選擇。設定上限時送 1 以上的整數（旅程次數也可選每天一次 `onceByDay`）；選「不限」時送 `null`，確認表寫「不限」。`limits.message` 與 `limits.per_customer` 兩項都必須送出，不可省略欄位；不要用 `0` 或大數字代表不限。客戶已明講不限就直接採用，不要再追問數字。客戶只說「不限」而沒有指明是哪一項時，兩項分開確認。非 LINE 旅程的 limits.message 一律送 `null`，不要詢問付費訊息上限，但仍須請客戶決定旅程次數（`per_customer`）。 |
| Facebook / Instagram 24 小時規則 | 只適用 `facebook`／`instagram`：確認客戶知道每則訊息只會送給 24 小時內傳過訊息的人，尤其是有等待步驟，或由標籤、生日、自訂日期觸發的旅程。不要詢問標籤，也不要送 `fbTag`。 |
| Off-hours / OOS (休眠) | **預設關閉**：除非客戶明確要開啟，否則送出完整關閉視窗 `oos: { "enabled": false, "hour": 22, "minute": 0, "duration": 43200 }`（或 `oos: null` 由 server 補同一組預設）。**若 `enabled: true`**，必須與客戶確認並填寫 `hour`（整數 0–23）、`minute`（整數 0–59）、`duration`（秒）。**四個欄位一律同時存在**——`enabled: false` 時也不得省略 `hour`/`minute`/`duration`，殘缺物件會被 validate 擋下且會讓旅程在 console 開不起來。 |
| Trigger | 客戶描述的是「什麼情況下旅程要開始」（例如加入好友、被貼標籤、說出關鍵字）。觸發類型必須來自客戶明確選擇，或所選範本已帶的類型，不得自創、不得用相近但沒有出現在 `ma_procedure_validate` 說明裡的值。客戶要的情境目前沒有對應類型時，直接說明目前還不支援，並提出可行的替代方案，不要硬湊 payload。這與 `ma_procedure_trigger` 無關：後者只是對進行中的旅程補觸發一位顧客，不需要特別的觸發節點。完整規則（類型內容、tag／keyword 的條件）照所選類型確認。觸發類型與平台必須是支援的組合（見下方 **Trigger × platform**）；生日與自訂日期欄位另見 **Date triggers**。 |
| Content and steps | Copy or template shape per message node; multi-step journeys need step-by-step customer confirmation. **Fixed clock schedules** (e.g. daily HH:MM): confirmation MUST disclose the **next fire** relative to now (if today’s slot already passed → next calendar occurrence, usually tomorrow). Prefer relative short windows when the goal is near-term verification. |
| Message step `skipOOS` | Add **only** if the customer explicitly wants that message node to bypass OOS; otherwise **omit** the field. |
| Switches | `enabled` and whether to publish immediately after create (publish only after explicit customer approval via `ma_procedure_publish`). |
| Final sign-off | Show final payload table and receive explicit customer approval before API calls. |

Phrases like "same as before" or "you decide" are **not** literal values. Keep asking until every item has a **literal, actionable** answer.

### Trigger × platform

Only these combinations can be created (the Console offers them and the runtime can fire them). Anything else is rejected with `error/ma-payload-trigger-platform-unsupported`.

| Trigger | line | facebook | instagram | whatsapp | livechat |
|---|---|---|---|---|---|
| `join` | ✓ | ✓ | ✓ | ✓ | — |
| `rejoin` | ✓ | — | — | — | — |
| `tag` | ✓ | ✓ | ✓ | ✓ | — |
| `keyword` | ✓ | ✓ | ✓ | ✓ | — |
| `birthday` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `customFieldDate` | ✓ | ✓ | ✓ | ✓ | ✓ |

If the customer wants a combination that is not listed (e.g. a LiveChat keyword journey), say it is not supported in customer language and offer a supported alternative; do not build the payload anyway.

### Date triggers (birthday / customFieldDate)

**When to offer:** `birthday` when the journey is driven by each customer's birthday; `customFieldDate` when it is driven by another date stored in a custom customer field (自訂欄位), such as a membership expiry or anniversary.

**`birthday`** — ask which period the customer means, confirm it in customer language, then set `data.conditions` to exactly one string:

| Customer says | `data.conditions` | When it runs |
|---|---|---|
| 生日當天 | `day` | Every day, for customers whose birthday is that day |
| 生日當月（例如「生日月禮券」） | `month` | Only on the 1st of each month, for that month's birthdays |
| 下個月生日（提前一個月） | `nextMonth` | Every day, for customers whose birthday is next month |

**`customFieldDate`** — two steps, in order:

1. Call `crm_custom_field_list`. If `enabled` is `false`, or no field has `type: "date"`, tell the customer the journey cannot be built yet: custom fields must be enabled and a date field created in Console first. **Stop** — do not call `ma_procedure_validate` / `ma_procedure_create`, and never invent a `fieldId`.
2. Otherwise show the `date` fields **by name**, let the customer pick one (e.g. 「會員到期日」), and ask how many days before that date the journey should start (a positive integer; 0 is not allowed). Set `data.conditions` to `{ "fieldId": "<id of the chosen field>", "daysBefore": <days> }`.

**LiveChat:** LiveChat journeys support only `birthday` and `customFieldDate`.

**Repeat entry (`nextMonth` especially):** a `nextMonth` journey is evaluated every day for a whole month. A customer who has finished the journey enters it again on the next day's scan unless `limits.per_customer` caps it; `onceByDay` only blocks the same day. Before `ma_procedure_publish`, confirm the per-customer entry limit (旅程次數) with the customer in these terms — typically 1 for "send once" — even if it was already filled in the checklist.

**Create is a draft:** a created date journey does nothing until `ma_procedure_publish`. Say so when reporting the create result.

**First run after publish — always tell the customer (customer language):**

- Date triggers are evaluated by one scan per day at **00:00 Asia/Taipei time** — not the organization's own timezone.
- `day` and `customFieldDate` journeys published after today's 00:00 scan first run at **tomorrow's 00:00** scan.
- `month` runs only on the **1st of each month** — a journey published on the 5th first runs on the 1st of next month.
- `customFieldDate` picks customers whose field date is `daysBefore` days after the scan date (e.g. `daysBefore: 3` on the 10th → field date the 13th).
- `nextMonth` is evaluated every day (see Repeat entry above).
- The scan also requires the journey to be within `startTime`/`endTime`; a later `startTime` means the first run is the first 00:00 scan on or after it.

## Mandatory agent workflow

1. Confirm `orgId`. For a request based on an existing journey, follow `references/existing-journeys.md`; steps 2, 6 and 7 below differ for it as noted. For catalog-backed creation: `ma_template_list` → pick available → `ma_template_get` (never clone packaged fixtures as runtime source). Blank canvas may skip discovery.
2. Run a **gap check** against this checklist (plus any `requiredInputs` from `ma_template_get`); any gap → **questions only, no write MCP calls**. Existing journey: values in `content` are not gaps once the customer approves the summary.
3. After the customer fills gaps, assemble the JSON payload from the retrieved skeleton (or blank-canvas assembly):
   - Values only from the customer, plus wiring-only ids/positions.
   - Keep catalog-materialized root `templateType` as returned; for blank canvas, set `authoringSource: "blank-canvas"` and omit (or use `all`).
   - Preserve catalog `templateId`/`version` in your explanation for drift diagnosis.
   - For customer-derived `startTime` / `endTime` instants, follow `skills/insightark-universal-workflow/references/timezone-policy.md` (default Asia/Taipei when timezone omitted; never invent date-only clock bounds).
4. Show a compact final field table and get explicit customer sign-off. For schedule fields include **customer intent** and **MCP input** (and note equivalent UTC storage when helpful).
5. For any preview-required message step (non-`text/plain` or quick replies), follow `skills/insightark-universal-workflow/references/rich-preview-gate.md` (preview + journey timing, wait for approval). Text-only steps without quick replies need confirmation only.
6. (Catalog and blank-canvas only; an existing journey's `content` skips `ma_procedure_validate` and goes to step 7.) Call `ma_procedure_validate` with `orgId` and `payload`; if `valid === false`, parse `errors` (array of `{ path, code, message, featureKey? }`) and **逐條用客戶語言說明**. See **Validate error remediation** below.
7. After successful validate (existing journey: after the customer approves the summary), confirm with the user, then call `ma_procedure_create` with `orgId` and `payload` (**draft only**). Cap at **three** validate-fix rounds; on the existing-journey route, at three create-fix rounds.
8. Publish only with explicit approval via `ma_procedure_publish`.
9. After successful publish, **always** call `ma_procedure_get` before telling the customer the journey is live. Explain `status` (derived from enabled / pausing / editing / time window):
   - `progress` — live and accepting triggers in window
   - `scheduled` — published; waiting for `startTime` (no extra publish when time arrives)
   - `pausing` — published but paused (possible active-journey quota); explain and **ask** before `ma_procedure_pause action=resume`
   - `terminated` — `enabled` is false; not live
   - `done` — past `endTime`; not live
   - `editing` — still a draft (publish did not leave editing); not live
   - other — do not claim the journey is live
   Never auto-resume without confirmation.
   For `birthday` / `customFieldDate` journeys, also tell the customer when the first run happens (see **Date triggers → First run after publish**).

**Trigger guardrail:** call `ma_procedure_get` first to verify `status` is `progress` before `ma_procedure_trigger`. Drafts, paused, before start window, ended, or disabled procedures return HTTP 400 `error/ma-trigger-not-allowed`.

## Prerequisite knowledge (summary)

- **Graph**: `nodes[]` + `edges[]` are the editor graph; server `transformToProcedure` derives runtime `trigger` / `start` / `steps` from edges. Missing `message.data` (and similar) can break the console editor.
- **Message**: `text/plain` needs `data.content`. For `application/x-template` or other rich LINE payloads, hand construction to `insightark-messaging` and its `references/TEMPLATE_GUIDELINES.md` rather than duplicating schema here.
- **Button click branches (Studio only):** use a `group` (`data.type: "click"`) plus **one `condition` node per branch** (`click` or `n-click`). Each condition MUST have **exactly one** outgoing edge. Named `click` conditions list `data.buttons[].id` as `` `${messages[].template}_elements.${elementIndex}.buttons.${buttonIndex}` ``. You MUST set a stable client-supplied `messages[].template` on the source card **before** wiring those ids (server-generated template ids cannot be predicted). Eligible buttons exclude phone, location, and non-http(s) URL buttons. `n-click` has **no** `buttons`. `clickType: "any"` does not need named button ids / `message.template` membership.
- **Forbidden:** `condition.data.event`, `branches`, `sourceMessageNodeId`, or one condition with multiple `sourceHandle` outgoing edges (skill-invented DSL). Validate will reject these.

## Structural fixtures (docs / drift only)

Packaged copies under [`references/fixtures/`](references/fixtures/) mirror server catalog skeletons for documentation and CI drift checks:

| Catalog `templateId` | Fixture file |
|----------------------|--------------|
| `line-linear-message` | `line-linear-message.json` |
| `line-join-welcome` | `line-join-welcome.json` |
| `line-tag-follow-up` | `line-tag-follow-up.json` |
| `line-tag-click-branch` | `ma-tag-trigger-click-branch-skeleton.json` |
| _(blank-canvas)_ keyword branch | `ma-tag-keyword-branch-skeleton.json` |

**Runtime catalog:** always `ma_template_get`. Do not treat catalog fixtures as live clone sources. The keyword-branch fixture is blank-canvas-only (not a catalog archetype).

**Structure only may be kept as-is** after retrieval (node/edge topology, Studio discriminators, stable wiring ids such as `tplCard001`). Recompute derived button ids if message `template` or nested structure changes.

### Retrieved skeleton MUST replace (fail-until-replaced)

Every `<REQUIRED_FROM_CUSTOMER…>` value MUST be replaced with a customer-confirmed literal before `ma_procedure_validate`. Unreplaced placeholders fail validate. At minimum replace:

| Path | Why |
|------|-----|
| `orgId`, `name`, `platform` | Identity / channel |
| root `templateType` | Wiring — already set from catalog get, or blank-canvas `all`; **not** a customer checklist item |
| `enabled` | Whether journey is enabled when later published |
| `startTime`, `endTime` | Schedule |
| `limits.*` | Quotas |
| `oos.*` | Off-hours policy |
| trigger rules / tags | Tag triggers: `match` (`any`\|`all`) + `tags` only — never a tag `event` |
| message copy, waits, URLs, buttons | Content / behavior |
| group `timeout.value` + `timeout.unit` (`minute`\|`hour`\|`day`), allowMulti | **Click groups only** — collect value and unit; **never** calculate or author `time` / `timeType` seconds for click |
| keyword group `time` + `timeType` | **Keyword groups only** — Studio seconds + unit; see blank-canvas recipes (not click `timeout`) |

Do **not** tell the customer a journey is published after `ma_procedure_create` alone — call `ma_procedure_publish` only after explicit approval.

## Example JSON (linear shape only)

The block below illustrates **structure only** for blank-canvas journeys **without** button branches. Prefer `ma_template_get` for catalog archetypes. **Do not** copy business fields before the customer confirms each field.

```json
{
  "authoringSource": "blank-canvas",
  "orgId": "<REQUIRED_FROM_CUSTOMER>",
  "name": "<REQUIRED_FROM_CUSTOMER>",
  "enabled": "<REQUIRED_FROM_CUSTOMER_BOOLEAN>",
  "platform": "<REQUIRED_FROM_CUSTOMER>",
  "startTime": "<REQUIRED_FROM_CUSTOMER_ISO8601_WITH_TIMEZONE>",
  "endTime": "<REQUIRED_FROM_CUSTOMER_ISO8601_WITH_TIMEZONE>",
  "limits": { "message": "<REQUIRED_FROM_CUSTOMER_POSITIVE_INT_OR_NULL>", "per_customer": "<REQUIRED_FROM_CUSTOMER_POSITIVE_INT_ONCEBYDAY_OR_NULL>" },
  "oos": {
    "enabled": "<REQUIRED_FROM_CUSTOMER_BOOLEAN>",
    "hour": "<REQUIRED_FROM_CUSTOMER_OOS_HOUR>",
    "minute": "<REQUIRED_FROM_CUSTOMER_OOS_MINUTE>",
    "duration": "<REQUIRED_FROM_CUSTOMER_OOS_DURATION_SECONDS>"
  },
  "nodes": [
    { "id": "s1", "type": "start", "position": { "x": 0, "y": 0 } },
    {
      "id": "t1",
      "type": "trigger",
      "data": "<REQUIRED_FROM_CUSTOMER_TRIGGER_RULES>",
      "position": { "x": 120, "y": 0 }
    },
    {
      "id": "m1",
      "type": "message",
      "data": {
        "name": "<REQUIRED_FROM_CUSTOMER_STEP_NAME>",
        "waitTime": "<REQUIRED_FROM_CUSTOMER_OR_ZERO_CONFIRMED>",
        "messages": [
          {
            "index": 0,
            "contentType": "<REQUIRED_FROM_CUSTOMER_CONTENT_TYPE>",
            "data": "<REQUIRED_FROM_CUSTOMER_MESSAGE_PAYLOAD>"
          }
        ]
      },
      "position": { "x": 240, "y": 0 }
    },
    { "id": "e1", "type": "end", "position": { "x": 360, "y": 0 } }
  ],
  "edges": [
    { "source": "s1", "target": "t1" },
    { "source": "t1", "target": "m1" },
    { "source": "m1", "target": "e1" }
  ]
}
```

## Template discovery error remediation

| Situation | What to do |
|-----------|------------|
| `error/ma-template-not-available` without reasons | Unknown or non-agent-ready id — re-run `ma_template_list`; offer an available LINE archetype or blank canvas |
| `error/ma-template-not-available` with `unavailableReasons` | Explain reasons in customer language; do not call get/create for that template; offer available alternative |
| `platform_not_integrated` | Channel not connected for this org |
| `ga4_service_not_enabled` / `ga4_domain_not_configured` | GA4 entitlement and/or domain missing — do not treat domain alone as enough |
| `ec_not_enabled` / `ec_provider_not_enabled` | EC / provider not enabled |
| feature_not_enabled + featureKey | Missing feature (for example featureKey=ma_sticker) — name that feature to the customer |
| Discovery code ma_not_available | Marketing Automation product not available for the org |
| Validate after discovery succeeds but capability changed | Trust current validate/create errors; discovery was advisory — re-list or fall back to available archetype / blank canvas |
| `error/ma-studio-ga4-service-not-enabled` / `error/ma-studio-feature-not-enabled` | Same facts as discovery; `featureKey` may be present on feature errors |
| No catalog archetype covers customer intent (e.g. tagging action, keyword branch, rejoin) | Acknowledge the gap; after customer OK, author blank-canvas using recipes below |

## Validate error remediation

Group related codes; fix **wiring**, not copy, unless the code is clearly about content.

The same code returned by `ma_procedure_create` or `ma_procedure_update` is handled the same way. Where a fix says to re-validate, the existing-journey route calls `ma_procedure_create` (or `ma_procedure_update`) again with the corrected value instead.

### Schedule / journey bounds

| Code | What to do |
|------|------------|
| `error/ma-studio-start-in-past` | Journey `startTime` cannot be in the past. Ask for a start instant that is **now or later** (timezone per universal policy), then re-validate. For a journey created from existing `content`, do not validate: call `ma_procedure_create` again with the corrected time. |

### Shape / type

| Code | What to do |
|------|------------|
| `error/ma-payload-unsupported-condition-shape` | Remove `event` / `branches` / `sourceMessageNodeId`; clone Studio fixture |
| `error/ma-payload-unsupported-condition-type` | Use allowlisted `data.type` (`click` / `n-click` / keyword / sticker variants) |
| `error/ma-payload-invalid-platform` | `platform` must be exactly one of `line`, `facebook`, `instagram`, `whatsapp`, `livechat` (lowercase). Confirm the channel with the customer; never send `all` / `messenger`. |
| `error/ma-payload-unsupported-trigger-type` | Trigger `data.type` is not one of the six supported types. Explain the scenario is not supported; do not substitute a look-alike value. |
| `error/ma-payload-trigger-platform-unsupported` | The trigger is not available on this platform (see **Trigger × platform**). Ask the customer to change trigger or channel. |
| `error/ma-payload-invalid-trigger-conditions` | `birthday` needs `day` / `month` / `nextMonth`; `customFieldDate` needs `{ fieldId, daysBefore }` with a positive integer. Re-confirm with the customer. |
| `error/ma-custom-field-date-field-unavailable` | Custom fields are disabled, the field no longer exists, or it is not a date field. Re-run `crm_custom_field_list` and follow **Date triggers** step 1–2. Also returned by `ma_procedure_publish` if the field was deleted or changed after create; the journey stays a draft. |

### Group + timing

| Code | What to do |
|------|------------|
| `error/ma-payload-condition-group-missing` | Point `groupId` at an existing `group` node |
| `error/ma-payload-condition-group-type` | Click conditions need `data.type: "click"` on the group |
| `error/ma-payload-condition-group-click-type` | Set `clickType` to `any` or `button` |
| `error/ma-payload-condition-group-duration-shape` | **Click groups:** use only `data.timeout: { value, unit }`; remove raw `time` / `timeType` |
| `error/ma-payload-condition-group-timeout-value` | Set `timeout.value` to a customer-confirmed positive whole number |
| `error/ma-payload-condition-group-timeout-unit` | Set `timeout.unit` to `minute` \| `hour` \| `day` |
| `error/ma-payload-condition-group-time-type` | Click: repair via `timeout.unit`. **Keyword groups:** set Studio `timeType` to `minute` \| `hour` \| `day` |
| `error/ma-payload-condition-group-time` | Click: repair via `timeout`. **Keyword groups:** set Studio `time` to non-negative seconds (`value * unit factor`) |

**Click duration authoring:** ask value + unit; write `group.data.timeout`. Never calculate seconds for click groups.

**Keyword duration authoring:** ask value + unit in business language, then write Studio `timeType` (= unit) and `time` (= seconds). Do **not** use click `data.timeout` on keyword groups (intent-only compile is click-only).

### Source + edges

| Code | What to do |
|------|------------|
| `error/ma-payload-condition-source-missing` | Set non-empty `condition.data.source` and `group.data.source` to a message node |
| `error/ma-payload-condition-source-mismatch` | Set `condition.data.source` equal to `group.data.source` |
| `error/ma-payload-condition-source-edge` | Exactly one incoming edge from that source message |
| `error/ma-payload-condition-edge-cardinality` | Exactly one outgoing edge per click/n-click condition |

### Sibling cardinality

| Code | What to do |
|------|------------|
| `error/ma-payload-condition-nclick-cardinality` | Exactly one `n-click` per click group |
| `error/ma-payload-condition-any-click-cardinality` | `clickType: any` → exactly one `click` |
| `error/ma-payload-condition-named-click-cardinality` | `clickType: button` → at least one named `click` |

### Buttons / template

| Code | What to do |
|------|------------|
| `error/ma-payload-missing-message-template` | Set stable `messages[].template`, then recompute button ids |
| `error/ma-payload-condition-buttons-empty` | Named click needs ≥1 button id |
| `error/ma-payload-condition-button-not-eligible` | Id must exist on source card (Studio eligibility) |
| `error/ma-payload-condition-button-duplicate` | Each button id owned by one sibling click only |

### Post-transform

| Code | What to do |
|------|------------|
| `error/ma-runtime-condition-not-executable` | Fix group/`groupId`/source/timing so transform fills condition `data` |
| `error/ma-runtime-condition-topology` | One edge per condition; end-target → `end`, else `children: [target]` |

Do **not** try to fix these by only editing message copy.

## Blank-canvas recipes (standard edition)

Use when catalog has no matching archetype. Always set `authoringSource: "blank-canvas"`, complete the checklist, validate, create draft, then publish with approval.

### Keyword-branch (hit / miss)

Topology: trigger → guide `message` → keyword `group` + `right-keyword` / `n-keyword` (optional `wrong-keyword`) → per-branch actions → `end`.

Structural reference: [`references/fixtures/ma-tag-keyword-branch-skeleton.json`](references/fixtures/ma-tag-keyword-branch-skeleton.json).

Keyword `group.data`: `type: "keyword"`, `source` = guide message id, `keywordType` (`keyword` \| `any`), `keywords` when type is `keyword`, `timeType` + `time` (seconds), optional `allowMulti`. Conditions: `groupId`, `source`, `type` ∈ `right-keyword` \| `n-keyword` \| `wrong-keyword`. Edges: guide message → each condition (same pattern as click-branch).

### Customer attribute branch (客戶屬性)

Splits customers by what is already known about them (for example a tag), without waiting for a reply. Topology: previous node → two `customer_condition` nodes (match / no match) → per-branch actions → `end`.

```json
{
  "nodes": [
    {
      "id": "attr1",
      "type": "group",
      "className": "groupNode",
      "position": { "x": 360, "y": 0 },
      "data": { "source": "m1", "triggerType": "tag", "triggerCondition": [{ "type": "include", "tags": ["<REQUIRED_FROM_CUSTOMER_TAG>"] }] }
    },
    { "id": "yes1", "type": "customer_condition", "position": { "x": 360, "y": 40 }, "data": { "groupId": "attr1", "source": "m1", "type": "trigger" } },
    { "id": "no1", "type": "customer_condition", "position": { "x": 360, "y": 80 }, "data": { "groupId": "attr1", "source": "m1", "type": "n-trigger" } }
  ],
  "edges": [
    { "source": "m1", "target": "yes1" },
    { "source": "m1", "target": "no1" },
    { "source": "yes1", "target": "m2" },
    { "source": "no1", "target": "m3" }
  ]
}
```

- `source` is the id of the previous node, on the group and on both conditions. `type: "trigger"` = customers that match; `type: "n-trigger"` = customers that do not.
- The group has no `timeout` and no edge to or from it. Each `customer_condition` has one incoming edge from the previous node and exactly one outgoing edge.
- Tag form of `triggerCondition` with `triggerType: "tag"`: `[{ type: "include", tags: [...] }]` = has any of the tags; `[{ type: "exclude", tags: [...] }]` = has none of the tags. With several entries, all of them must match.
- Blank canvas: run `ma_procedure_validate` before create as usual. When the branch is added to an existing journey, `ma_procedure_create` or `ma_procedure_update` runs the same checks.

### Node recipes (minimal shapes)

Align with Super8 Studio / `marketing-automation-front-end` editor nodes. Do not invent alternate enums or wrappers.

| Intent | Node sketch |
|--------|-------------|
| Tag trigger | `trigger` with `data.type: "tag"`, `match` (`any`\|`all`), `tags: [...]` — no tag `event` |
| Keyword trigger | `trigger` with `data.type: "keyword"`, `conditions: [{ type: "keyword", value: ["…"] }]` (non-empty `value` list from customer) |
| Rejoin trigger | `trigger` with `data.type: "rejoin"` (LINE only; confirm rejoin semantics with customer) |
| Birthday trigger | `trigger` with `data.type: "birthday"`, `conditions: "day"` \| `"month"` \| `"nextMonth"` (period confirmed with customer; see **Date triggers**) |
| Custom-date trigger | `trigger` with `data.type: "customFieldDate"`, `conditions: { fieldId: "<id from crm_custom_field_list>", daysBefore: <positive integer> }` |
| Tagging action | Top-level node `type: "tagging"` with `data.tags: [...]` (and usually `data.type: "tagging"`). **Not** an `action` wrapper node. |
| Wait | Top-level `wait` with `data.waitTime` = non-negative integer **seconds** (Studio default often `300`; `0` means no delay). Prefer message-node `waitTime` only when delaying that message step (same seconds rule; `null` = off on messages). |
| Schedule | Top-level `schedule` with Studio clock fields (Asia/Taipei wall clock for `time`). Required: `data.type` ∈ `day` \| `week` \| `month`, and `data.time` as `"HH:mm"` (e.g. `"18:10"`). **day:** only `type` + `time`. **week:** also `data.week: number[]` weekday ints `0`–`6` (Sunday=`0`). **month:** also `data.month: number[]` day-of-month `1`–`31`, plus `data.hasLastDay: boolean`. Disclose **next fire** in the confirmation table (if today’s slot already passed → next occurrence). |
| Inbox | Top-level `type: "inbox"` with `data.inbox` **exactly** one of Studio values: `unassigned` \| `private` \| `done` (Console dropdown; no other values). For `private`, also set `data.userId` (org member objectId) and usually `data.displayName`. **Not** an `action` wrapper. Unknown inbox strings must not be used — runtime would silently treat them like unassigned. |

Wire with normal `edges` (`source`/`target`). Validate before create.

## Field reference (create / validate body)

| Field | Role |
|--------|------|
| `orgId` | Target org (customer-specified; must match session authority). |
| `templateType` (root) | Studio wiring. Catalog-backed: consume `ma_template_get` value (`defaultRootTemplateType`). Blank canvas: `authoringSource: "blank-canvas"` + omit → server `all`. Not a normal customer prompt. Separate from **`messages[].templateType`**. |
| `type` | Procedure type; often derived server-side — ask if the customer or template requires an explicit value. |
| `name` | Display name from the customer. |
| `enabled` | Whether the customer wants it enabled. |
| `platform` | Channel confirmed by the customer. |
| `startTime` / `endTime` | Schedule bounds from the customer; encode customer-derived instants per timezone-policy (default Asia/Taipei when timezone omitted). Confirm **customer intent** + **MCP input** before validate/create. |
| `limits` | Total / per-customer caps. Value meaning and the "unlimited" encoding are defined by the tool schema; follow it and never improvise. |
| `oos` | Off-hours / OOS settings confirmed by the customer. Full window only — `enabled` + `hour` + `minute` + `duration` together (or `null`); never a partial object. |
| `nodes` / `edges` | Graph shape; business content from the customer; ids/positions may be wiring-only. |

## Guardrails

- Org-scoped MCP tools require organization owner/admin; **business fields in the body must come from explicit customer input**, not silent presets.
- If you change the payload after customer sign-off, get renewed approval when business meaning changes.
- Do not paste internal Mongo procedure documents; use the MCP / shared MA procedure payload shape only.
- Never invent `template_button_click` / `branches` condition nodes; never fan out multiple `sourceHandle` edges from one condition.
- If authentication is missing, expired, revoked, or the host reports `401` / `403` / authentication-required, hand off to `insightark-session` for host OAuth recovery before retrying. Do not treat network/timeout/`5xx` failures as OAuth problems.
