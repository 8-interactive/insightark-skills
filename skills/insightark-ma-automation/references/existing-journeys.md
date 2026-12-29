# Existing journeys: copy, translate, update

Use this file when the customer refers to a 自動旅程 that already exists: copy it, translate it, build a new one from it, or change it.

## 1. Find and read

1. Find the journey with `ma_procedure_list` (filter by `name`), and confirm which one the customer means.
2. Call `ma_procedure_get` with `includeContent: true`. Keep `content`, `capabilities`, `procedure.status` and `procedure.updatedAt`.
3. Decide from `capabilities` (`create`, `duplicate`, `update`; each has `allowed` and `reasons`). Do not decide support from a list of trigger types of your own.

If the client shows `content` incompletely (cut off or summarized), do not send a create or a full-graph update based on it.

## 2. Choose the route

| Customer wants | Condition | Workflow |
|---|---|---|
| A new journey based on this one | `create.allowed` is `true` and `content.nodes` has 15 nodes or fewer | edit `content` → `ma_procedure_create` |
| A new journey based on this one | `duplicate.allowed` is `true`, and either `content.nodes` has more than 15 nodes or `create.allowed` is `false` | `ma_procedure_duplicate` → `ma_procedure_update` with `nodePatches` |
| An exact copy, no content change | `duplicate.allowed` is `true` | `ma_procedure_duplicate` |
| A change to this journey itself | `update.allowed` is `true` (when `update.scope` is `"all"` and `create.allowed` is `false`, first apply "Open journey with content problems" below) | `ma_procedure_update` |
| A new journey, but the content fails the checks | `create.allowed` and `duplicate.allowed` are both `false` with `error/ma-payload-invalid`, and neither V5 nor V6 below applies | explain → after the customer gives the corrections, edit `content` → `ma_procedure_create` |
| Any of these | any other `false` | explain with section 6; no write call |

15 nodes is a rule of thumb for how much JSON an agent can resend reliably. It is not a server limit.

### Read → create

- Exactly two tool calls after the journey is found: read, then create. Do not call `ma_procedure_validate`: `capabilities.create` already checked the source, and `ma_procedure_create` runs the same checks and stores nothing when they fail. Do not call `ma_template_list` either.
- Send `content` as `payload` with the approved changes and the new `startTime` / `endTime`. Keep `templateType`, node ids, `messages[].template` and button ids.
- Keep click-group `timeout` and keyword-group `time` / `timeType` as read. Do not ask for a waiting time the content already has.
- When create returns `error/ma-payload-invalid`, correct the reported content with the customer and call create again, at most three rounds. For `error/ma-studio-start-in-past`, ask for a start that is now or later and call `ma_procedure_create` again with it.

### Copy → update

- Without a name or dates the copy is named after the source followed by 「 - 1」, starts at 00:00 seven days from today and ends at 23:59 twenty-one days from today, in the organization's timezone.
- Send the changes with `ma_procedure_update` on the new `procedureId`, with the `updatedAt` returned by the copy as `expectedUpdatedAt`.
- When `create.allowed` is `false` and `duplicate.allowed` is `true`, a button branch has a waiting time that is not a whole number of its unit. **Before copying**, find those nodes in `create.reasons[].errors`, ask the customer for a new waiting time for each, and put every confirmed `timeout` in the first `ma_procedure_update` together with the other changes. Never copy first and ask later. An exact copy that will not be updated does not need this.

### Update

- `expectedUpdatedAt` is the `updatedAt` last returned for this journey.
- `nodePatches`: text changes and translation. Each item is `{ id, data }`; every key in `data` replaces that whole key, so send the complete `messages` array of the node with only the text changed.
- `nodes` together with `edges`: adding or removing nodes or branches. Send the complete graph and keep the ids of existing nodes.
- Settings (`name`, `startTime`, `endTime`, `platform`, `limits`, `oos`) can be sent alone or with either form. In `limits`, send only the key that changes.
- Click-group waiting time is `data.timeout { value, unit }`; never send `time` / `timeType` for a click group.
- A draft whose start has passed needs a new `startTime` (and usually `endTime`) in the same update.
- `limits.message` (付費訊息上限) works only on LINE journeys. Do not send it for another platform; judge by the platform the journey will have after the update (the `platform` in the same update, otherwise the current one). Never send an `fbTag` other than `NO_TAG`: message tags are retired on every platform, and Facebook and Instagram journeys only reach customers who messaged within the last 24 hours. Clearing values (`limits.message: null`, `fbTag: "NO_TAG"`) are always accepted, and values the journey already holds never block an update.

#### Open journey with content problems

`update.allowed` is `true` for an open journey (`update.scope` is `"all"`) even when its stored content fails the create checks, because before the start every parameter can still change. `ma_procedure_update` runs the create checks on the resulting journey and saves nothing until they pass. So when `create.allowed` is `false`, read `create.reasons[].errors` **before** proposing the change, in this order:

1. `error/ma-studio-context-load-failed` or `error/ma-org-resource-not-found` → V6; no write call.
2. `error/ma-studio-platform-not-integrated` → V5; no write call.
3. Any other error (incomplete content, or a button-branch waiting time that is not a whole number of its unit, which also makes `create.allowed` `false` while `duplicate.allowed` stays `true`) → tell the customer with V1 what must be adjusted, together with the requested change, and ask for the corrections. Put the agreed corrections (for a waiting time, the new `timeout`) in the **same** `ma_procedure_update` as the requested change. Never send the requested change alone first.

## 3. Confirm before the write

Before `ma_procedure_create`, `ma_procedure_duplicate` or `ma_procedure_update`, show the customer the following and wait for explicit approval:

- the journey name, and what changes: text before and after, added or removed branches, settings
- the resulting 旅程期間
- for a new journey: the limits and off-hours window taken over from the source (`null` limits are 不限)
- for a copy without a given name or dates: the default name and dates above

Values already in `content` count as the customer's decisions once the customer approves this summary. Ask only about values the customer wants to change, values a check rejects, and the new 旅程期間.

Changed rich messages still go through `skills/insightark-universal-workflow/references/rich-preview-gate.md`.

When the status is `scheduled`, or `pausing` before the start, also say: 「這條旅程已排程，更新後會立即生效，不需要再發布」 (for `pausing`, say 暫停觸發中 instead of 已排程).

## 4. Report after the write

- Report the values the tool returned, not the values you intended to send.
- A new journey, a copy, or an updated draft is still a draft: say that it needs publishing. Publishing needs its own approval.
- `pausedByPlanLimit: true`: the content was saved, but the journey was paused because the plan's journey limit was reached.
- `followUpErrors`: the content was saved, but a follow-up step failed; suggest opening the journey in Console to confirm. Do not send the update again.

## 5. Version conflict (`error/ma-procedure-conflict`)

Nothing was saved. Read again with `includeContent: true` and compare `content` and the status with the version you read before.

- Both are the same: only background data such as daily statistics changed. Repeat the same approved update **once** with the new `updatedAt`; do not trouble the customer.
- They differ: use C1 or C2 and wait for approval before any further update.

Never repeat an update with a new `updatedAt` without this comparison. After a second conflict in a row, stop and tell the customer.

## 6. Customer wording when something is not possible

Always tell the customer which journey was found, why it cannot be handled, and a next step that works in its current state. Never say the journey cannot be found or read when the read succeeded. Never show error codes, English tool messages, JSON, field names or node ids.

**Open** = 編輯中, 已排程, or 暫停觸發中 before the start. **Locked** = 進行中, 已結束, 已終止, or 暫停觸發中 after the start; Console does not allow content changes then, and shows 『檢視旅程』 instead of 『編輯旅程』.

### Trigger not supported — `error/ma-procedure-unsupported-type`

Every sentence starts with: 「我找到『{旅程名稱}』這條旅程了，也看得到內容。不過它是由{觸發方式}觸發，InsightArk 目前不支援複製或修改這類旅程，」 and continues:

| Case | Continuation |
|---|---|
| U1. Copy wanted, any state | 「請到後台的自動旅程列表使用『複製旅程』。」 |
| U2. Change wanted, open | 「請到後台的自動旅程列表使用『編輯旅程』。」 |
| U3. Content change wanted, locked | 「而且它目前的狀態是『{狀態}』，後台也不能再修改內容。請到後台的自動旅程列表使用『複製旅程』，再修改複製出來的新旅程。」 |
| U4. Only `{可調整設定}` wanted, started and not ended or terminated (no such setting on the platform → U3) | 「請到後台的自動旅程列表，從這條旅程的選單開啟『檢視旅程』，在『基本設定』調整{可調整設定}後儲存。如果後台顯示內容有錯誤而無法儲存，請改用『複製旅程』，再修改複製出來的新旅程。」 |

### Journey has started — `error/ma-procedure-field-locked`, or `update.scope` is `limits-and-tag`

| Case | Wording |
|---|---|
| S1. `{可調整設定}` exists, and a copy or create is allowed | 「我找到『{旅程名稱}』這條旅程了。它已經開始，目前狀態是『{狀態}』，所以流程、訊息、名稱和時間都不能再修改，只能調整{可調整設定}。如果要改內容，我可以幫您建立一份新的草稿，改好後再發布。」 |
| S2. No `{可調整設定}` on this platform | 「我找到『{旅程名稱}』這條旅程了。它已經開始，目前狀態是『{狀態}』，所以流程、訊息、名稱和時間都不能再修改，其他設定也已經鎖定。如果要改內容，我可以幫您建立一份新的草稿，改好後再發布。」 |
| S3. Neither copy nor create is allowed because of content | S1 or S2 with the last sentence replaced by 「如果要改內容，我可以幫您建立一份新的草稿，但有些內容要先調整：{位置與需要調整的內容}。請告訴我要怎麼調整。」 |

### Journey has ended or was terminated — `error/ma-procedure-state-not-editable`

| Case | Wording |
|---|---|
| E1. A copy or create is allowed | 「我找到『{旅程名稱}』這條旅程了。它目前的狀態是『{狀態}』，不能再修改。如果想沿用內容，我可以幫您建立一份新的草稿，設定新的旅程期間後再發布。」 |
| E2. Neither is allowed because of content | 「我找到『{旅程名稱}』這條旅程了。它目前的狀態是『{狀態}』，不能再修改。如果想沿用內容，我可以幫您建立一份新的草稿，但有些內容要先調整：{位置與需要調整的內容}。請告訴我要怎麼調整。」 |

### Changed after it was read — `error/ma-procedure-conflict`

| Case | Wording |
|---|---|
| C1. The change is still possible | 「『{旅程名稱}』在我讀取之後有更新過，為了不蓋掉別人的修改，我這次沒有儲存。我已經重新讀取最新內容，差異是：{差異}。請確認是否要在最新內容上套用這次修改。」 |
| C2. The new state or content no longer allows it | 「『{旅程名稱}』在我讀取之後有更新過，為了不蓋掉別人的修改，我這次沒有儲存。」 followed by the sentence of the situation that now applies |

### Setting not used on this platform — `error/ma-procedure-setting-not-applicable`

Nothing was saved. `platform` is the journey's platform after the update and `fields` lists the settings that do nothing there.

| Case | Wording |
|---|---|
| N1. The platform has `{可調整設定}` | 「『{旅程名稱}』的發送平台是{發送平台}，{不適用說明}，所以我這次沒有儲存。{發送平台}的旅程可以設定的是{可調整設定}。要不要只儲存其他修改？」 |
| N2. The platform has no `{可調整設定}` | 「『{旅程名稱}』的發送平台是{發送平台}，{不適用說明}，所以我這次沒有儲存。要不要只儲存其他修改？」 |

When the customer agrees, send the same update without those settings (with the same `expectedUpdatedAt`). When nothing else was requested, drop the last question.

### Content check failed — `error/ma-payload-invalid`

| Case | Wording |
|---|---|
| V1. Change wanted, open | 「我找到『{旅程名稱}』這條旅程了，但下面的內容要先調整，才能更新：{位置與需要調整的內容}。請告訴我要怎麼調整，或到後台的自動旅程列表使用『編輯旅程』修改。」 |
| V2. New journey wanted, any state | 「我找到『{旅程名稱}』這條旅程了，但下面的內容要先調整，才能建立新的旅程：{位置與需要調整的內容}。請告訴我要怎麼調整，我會用調整後的內容建立新的草稿。」 |
| V3. Started, only `{可調整設定}` wanted, Console may still save it | 「我找到『{旅程名稱}』這條旅程了。它有部分內容不符合 InsightArk 的檢查（{位置}），所以我沒辦法幫您調整{可調整設定}。請到後台的自動旅程列表，從這條旅程的選單開啟『檢視旅程』，在『基本設定』調整後儲存。如果後台也顯示內容有錯誤，這條旅程就不能再調整了，我可以幫您用修正後的內容建立一份新的草稿。」 |
| V4. Started, only `{可調整設定}` wanted, Console rejects it too | 「我找到『{旅程名稱}』這條旅程了。它的內容不完整（{位置}），而旅程已經開始，內容不能再修改，所以 InsightArk 和後台都沒辦法儲存新的{可調整設定}。我可以幫您用修正後的內容建立一份新的草稿。」 |
| V5. The platform is not connected, any goal | 「我找到『{旅程名稱}』這條旅程了，但{發送平台}目前沒有串接，InsightArk 和後台都無法儲存。請先在後台恢復{發送平台}的串接，完成後告訴我，我再繼續。」 |
| V6. The organization data could not be loaded or found | 「我找到『{旅程名稱}』這條旅程了，但目前暫時無法完成檢查，這次沒有做任何修改。請稍後再試一次。」 |

Choose from `errors[].code`, in this order:

1. `error/ma-studio-context-load-failed` or `error/ma-org-resource-not-found` → V6.
2. `error/ma-studio-platform-not-integrated` → V5.
3. Started journey, only `{可調整設定}` wanted:
   - V4 when any error is `error/ma-studio-missing-action-node`, `error/ma-studio-invalid-name`, or `error/ma-studio-node-validation-failed` on a node whose `type` is not `condition` (Console has an equivalent check).
   - V3 for every other error, including `error/ma-studio-node-validation-failed` on a `condition` node.
4. Otherwise V1 or V2.

Apply steps 1 and 2 before S3 and E2 as well: when a copy or create is refused for one of those codes, answer V6 or V5 and do not ask the customer to adjust content. After that, when the customer wants to change the content of a started journey, use S1 to S3, not V1.

### Values

| Placeholder | Value |
|---|---|
| `{狀態}` | `editing` 編輯中, `scheduled` 已排程, `progress` 進行中, `pausing` 暫停觸發中, `done` 已結束, `terminated` 已終止 |
| `{可調整設定}` | LINE → 付費訊息上限; Facebook, Instagram, WhatsApp and LiveChat → none |
| `{發送平台}` | `line` LINE, `facebook` Facebook, `instagram` Instagram, `whatsapp` WhatsApp, `livechat` LiveChat |
| `{不適用說明}` | `limits.message` → 付費訊息上限只在 LINE 的旅程有作用; `fbTag` → 訊息標籤已經停用; both → the two joined with 「，」 |
| `{觸發方式}` | `shopline`, `shopify`, `cyberbiz` → 電商事件（SHOPLINE／Shopify／Cyberbiz）; starts with `GA_` → GA 事件; `api` → Super 8 API; `bot` → 機器人; `superlink` → Super Link; `ma` → 其他自動旅程 |
| `{位置}`, `{位置與需要調整的內容}` | What the step shows in Console, for example its message text or 「按鈕分支的等待時間」 |

For any other trigger value or an unsupported condition, replace 「它是由{觸發方式}觸發」 with 「它使用了 InsightArk 目前不支援的觸發方式或判斷條件」.

## 7. Other errors

- `error/procedure-not-found`: the journey was deleted or belongs to another organization. Find it again with `ma_procedure_list`.
- `error/ma-procedure-invalid-args`: correct your own arguments; do not bring the error to the customer. Ask only when a value the customer gave is the cause, for example a date that does not exist.
