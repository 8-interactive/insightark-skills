# Changelog

## 2.23.0 — Facebook / Instagram message tags removed

- Meta retired the update message tags, so Facebook and Instagram messages can only reach customers who messaged within the last 24 hours. `broadcast_create` and `broadcast_audience_preview` no longer have a `messageTag` parameter; passing one at the top level or inside a message is rejected before any credit is used. Audience previews already leave out customers outside the window, except for customer groups saved as a fixed list or built from an earlier broadcast's results, which count every member. In addition, `messaging_customer_send_message` returns `error/messaging-window-closed` or `error/customer-unreachable` instead of accepting a tag.
- `ma_procedure_validate` / `ma_procedure_create`: `fbTag` is no longer required for Facebook / Instagram journeys and should be omitted. `NO_TAG` is still accepted; any real tag is rejected with `error/ma-payload-invalid-fb-tag`. Existing journeys that store a tag keep running, and the tag has no effect.
- `ma_procedure_update` refuses an `fbTag` other than `NO_TAG` on every platform with `error/ma-procedure-setting-not-applicable` and 0 credits, so after the start only 付費訊息上限 on a LINE journey can still change. `content.fbTag` from `ma_procedure_get` is always `NO_TAG`, and `ma_procedure_duplicate` drops a stored tag.
- `insightark-broadcast-manager` and `insightark-ma-automation` explain the 24-hour window instead of asking the customer to pick a tag.
- Release ordering: the matching InsightArk MCP server change should be deployed first. Against an older server, a Facebook / Instagram journey without `fbTag` is rejected with `error/ma-payload-missing-fb-tag`.

## 2.22.1 — Existing-journey updates: refusals before credits, platform-only settings (S8N-13455)

- `ma_procedure_create`, `ma_procedure_duplicate` and `ma_procedure_update` now check the content before any credit is used: `error/ma-payload-invalid` (including a start in the past, a platform that is not connected, and organization data that cannot be loaded) costs 0 credits and comes with `errorCode` next to `error`, like the other refusals. Only what is found at the moment of saving (someone else's newer change, a journey that has just started) still costs the call.
- `ma_procedure_update` refuses, with `error/ma-procedure-setting-not-applicable` (`platform`, `fields`) and 0 credits, a `limits.message` on a journey that is not on LINE and an `fbTag` other than `NO_TAG` on a journey that is not on Facebook or Instagram. The platform after the update counts; clearing values and values the journey already holds are always accepted.
- `insightark-ma-automation` (`references/existing-journeys.md`): before changing an open journey whose `create.allowed` is `false`, read `create.reasons` first; ask for the content corrections and send them in the same update as the requested change, or answer with V5 / V6 when the platform is not connected or the organization data cannot be loaded. New customer wording N1 / N2 for a setting that does nothing on the journey's platform.

## 2.22.0 — Copy, translate and update existing 自動旅程 (S8N-13455)

- `ma_procedure_get` accepts `includeContent: true` and then also returns `content` (the full journey in the `ma_procedure_create` payload shape) and `capabilities` (whether create, duplicate and update accept it, with reasons). Without it the response is unchanged.
- New write tool `ma_procedure_duplicate`: copy a journey on the server into a new draft. Default name is the source name followed by 「 - 1」; default schedule starts in 7 days and ends in 21 days in the organization timezone.
- New write tool `ma_procedure_update`: edit a journey in place with `nodePatches`, or `nodes` together with `edges`, and / or settings. `expectedUpdatedAt` prevents overwriting someone else's change. Published journeys change immediately; after the start only the 付費訊息上限 and the message tag can change.
- `insightark-ma-automation`: new `references/existing-journeys.md` with the route table (read → create, or copy → update), the confirmation and conflict rules, and the customer wording for journeys that cannot be handled. A journey based on existing `content` goes to `ma_procedure_create` without `ma_procedure_validate`; catalog and blank-canvas journeys still validate first.
- `insightark-ma-automation`: new 客戶屬性 branch recipe (`customer_condition` with a tag `triggerCondition`).
- `write-lifecycle` lists both write tools.
- Release ordering: the matching InsightArk MCP server change (number8-next) must be deployed first. An older server rejects `includeContent` and does not list the two new tools.

## 2.21.1 — Fix `insightark-investigator` frontmatter YAML

- `insightark-investigator`: quote the `when_to_use` value. The unquoted `(客服數據: 案件統計, …)` added in 2.18.0 made strict YAML parsers (e.g. deepagents `yaml`) reject the frontmatter with `Nested mappings are not allowed in compact mappings`, so hosts using a strict parser skipped the skill. Wording is unchanged. (Same fix as 2.20.1 on the main line.)

## 2.21.0 — Inbox transition history and inbox change tools (S8N-13336)

- New read tool `messaging_inbox_transition_list`: 1:1 customer inbox transition history from the new `InboxTransition` record — when, from which inbox to which (未指派／已指派／完成／聊天機器人／垃圾匣), and who or what did it (`actor`: member via Console／InsightArk／Copilot, 自動旅程, 主題聊天機器人, Super Agent, 智能調度, ORRA, member removal, system). Customer mode (`customerId`, oldest first) or organization mode (`atFrom`/`atTo`, at most 92 days, filters, `distinctCustomers`, keyset `cursor`). Pre-release history appears as `source: "migrated"` once the server migration has run. LINE group conversations are not included.
- New read tool `org_member_list`: current members with `fields` (email only on request) and `userIds` lookup with `notFoundUserIds` for former members.
- New write tool `messaging_customer_inbox_update`: move one 1:1 customer to another inbox; returns authoritative `result` and `rerouted` (`offline_delegate`, `assignee_not_member`, `other`). The assignment email names 聊天機器人 as the assigner. A move to 聊天機器人 (`bot`) arms the 5-minute return to 未指派 (recorded as a system action, skipped if a member has meanwhile taken or completed the conversation) and the result carries `botFallbackScheduled`; when it is `false` no return was armed and the conversation stays in 聊天機器人 until someone moves it.
- `insightark-conversations` routes "who moved / assigned this customer" and "customers assigned in a period" questions to the history tool and resolves member ids with `org_member_list`; `insightark-messaging` adds the confirm-first inbox change workflow, including the bot fallback and the `botFallbackScheduled: false` wording; `write-lifecycle` lists the new write tool.
- Retention: inbox transition history is kept for 92 days (older records are deleted automatically and cannot be queried); history from before the feature release covers only the 1 month before the release. `insightark-conversations` and `insightark-messaging` state this.
- Release ordering: the matching InsightArk MCP server change (number8-next) must be deployed first (server first); until then the three tools are absent and the skills have nothing to route to.

## 2.20.1 — Fix `insightark-investigator` frontmatter YAML

- `insightark-investigator`: quote the `when_to_use` value. The unquoted `(客服數據: 案件統計, …)` added in 2.18.0 made strict YAML parsers (e.g. deepagents `yaml`) reject the frontmatter with `Nested mappings are not allowed in compact mappings`, so hosts using a strict parser skipped the skill. Wording is unchanged.

## 2.20.0 — Custom 群發訊息 name on `broadcast_create` (S8N-13239)

- `broadcast_create` accepts an optional `name`: the 群發訊息 name shown in the Console list. Leading and trailing whitespace is removed; a blank, whitespace-only, over-long or non-string `name` is rejected before any credit is used. Calls without `name` keep working.
- When `name` is omitted, the server writes a default name that includes the creation time in the organization timezone (the exact format lives in the `name` parameter description). Scheduled 群發訊息 use the creation time, not `scheduleAt`.
- Responses gain a `name` field: the `broadcast_create` acceptance response returns the name actually written, and every `broadcast_list` item and the `broadcast_get` `broadcast` return the stored name (`null` when none is stored). `broadcast_get` `options.name` is unchanged.
- `insightark-broadcast-manager`: the pre-create confirmation now includes the 群發訊息名稱 (the customer's, or one the agent proposes and the customer confirms). When the customer declines to name it, the agent omits `name` and says a default name with the creation time will be used; after creation it reports the response `name` with the `taskId`.
- Release ordering: the matching InsightArk MCP server change should be deployed first or in the same release window. The skill passes `name` only when the connected `broadcast_create` declaration offers it; against an older server it omits `name` and points the customer to the Console to rename.

## 2.19.0 — Send messages into LINE group conversations (群組對話, ORRAF-477)

- New write tool `messaging_chat_group_send_message`: send one to five LINE messages into one ChatGroup by `chatGroupId`. Same message／quickReply schema, preview gate and credit cost (10) as `messaging_customer_send_message`. The response carries `messages[].messageId` and `deliveryMode` (`reply` when a still-valid group reply token exists, otherwise `push`, which counts toward the LINE OA monthly quota). A group the LINE OA has left (`error/group-leave-lineoa`), a non-LINE group, or messages containing a personalization placeholder such as `<%= name %>` (`error/group-placeholder-unsupported`; a group has no single customer, so it would render blank) are rejected before any credit is used. Sent messages show in the Console 群組對話 room.
- `insightark-chat-groups`: no longer read-only; adds the send workflow (lock one `chatGroupId`, confirm group name and group-visible text, send serially per group, report `deliveryMode`, do not use `<%= name %>`). `write-lifecycle` lists the new write tool.
- Release ordering: the matching InsightArk MCP server change must be deployed first; until then the tool is absent and the skill has nothing to route to.

## 2.18.0 — Read-only customer-service data tools (客服數據, S8N-12991)

- Six new read-only InsightArk MCP tools mirror Console 數據總覽 → 客服數據: `cs_case_statistics_get` (案件統計), `cs_service_effect_get` (服務成效, optional `trendMetric` daily trend), `cs_member_performance_list` (成員績效), `cs_member_case_list` (one member's 案件處理紀錄), `cs_case_trend_get` (案件量趨勢 by creation and finish day), and `cs_case_heatmap_get` (7×24 時段分布). A case (案件) is an inbox-generated CSCase record, not a Jira ticket.
- Periods are resolved in the organization timezone and echoed in every response (`period.timezone`, start / end, previous window). Custom ranges follow the Console limits (3 calendar months, from 2015-01-01, up to this week's Sunday) and fail before any credit is used.
- `insightark-investigator`: new `references/CS_DATA.md` with the question → tool map, period limits and how to split an over-long range, metric definitions (seconds, 0–1 rates, `change.rate` is null when the previous period is 0), and the chart rule: present the figures first and ask the user before drawing (current agent or another charting tool); Copilot v2 `drawChart` does not cover heatmaps.
- Release ordering: the matching InsightArk MCP server change must be deployed first; until then the `cs_*` tools are absent and the skill has nothing to route to.

## 2.17.0 — `credits_usage` reports top-up packs and base allowance expiry (S8N-13250)

- `credits_usage` gains additive fields: `topup` (`remaining`, `packs[]` with `amount`, `remaining`, `expiresAt`; usable packs only), `totalRemaining`, `monthlyAllowanceExpiresAt` and `monthlyAllowanceExpired`. `remaining`, `used`, `monthlyAllowance` keep their monthly-bucket meaning; `creditExhausted` is now true only when `totalRemaining` is below 1. The `usage` object and the tool params are unchanged.
- `insightark-session`: describes the new fields and how to answer "還剩多少" (monthly allowance is charged first, top-up packs only cover the shortfall; an expired base allowance falls back to the free tier).
- Release ordering: the matching InsightArk MCP server change ships first; until then the new fields are simply absent and the skill falls back to the monthly `remaining`.

## 2.16.0 — BREAKING: MA quotas are explicit; `null` means unlimited (S8N-13258)

- **BREAKING** `ma_procedure_validate` / `ma_procedure_create`: `payload.limits` must carry both `limits.message` and `limits.per_customer`. `limits.message` is an integer >= 1 (total paid-message cap, LINE only) or `null` for no total message cap. `limits.per_customer` is an integer >= 1, `"onceByDay"`, or `null` for unlimited journeys per customer. Omitting either key is rejected with `error/ma-payload-invalid-limits` (the error tells the agent to send `null`), and `0`, negatives, decimals, numeric strings and other non-integer values are rejected for both keys. This replaces the 2.15.1 "omit the key for unlimited" rule; there is no transition period for 2.15.1 agents that omit a key.
- `ma_procedure_create` stores a `null` quota as an absent key, so the stored shape matches the Console's 不限. `ma_procedure_get` always returns both `limits` keys and shows unlimited as `null` (a legacy stored `0` reads back as `0`).
- Quota placeholders in `ma_template_get` skeletons, the skill fixtures and the `SKILL.md` payload example are now `<REQUIRED_FROM_CUSTOMER_POSITIVE_INT_OR_NULL>` (`limits.message`) and `<REQUIRED_FROM_CUSTOMER_POSITIVE_INT_ONCEBYDAY_OR_NULL>` (`limits.per_customer`); `NONNEG_INT` is gone. Both still block validation until replaced with a number or `null`.
- `insightark-ma-automation`: the quota rule now encodes a customer's 不限 as `null`, never omits a quota key, and never uses `0` or a large number for unlimited. For non-LINE journeys the skill sends `limits.message: null` without asking about a paid-message cap, and still asks about `per_customer`.
- E2E: `ma-validate-pause` sends `limits: { message: null, per_customer: 1 }` and asserts `payload.limits.message` equals `null` on `ma_procedure_validate` / `ma_procedure_create`.
- Release ordering: this pack is published when the release PR is merged to `main`, while the matching InsightArk MCP server ships with the production tag. Merge to `main` in the same release window as the server tag and deploy the tag right after; until then, 2.16.0 agents sending `null` are rejected by the old server. If the server tag is rolled back, revert this pack change on `main` (or re-publish 2.15.x).

## 2.15.2 — Customer name placeholder: only `name`, no code execution (S8N-13260)

- `insightark-messaging` TEMPLATE_GUIDELINES: `<%= name %>` / `<%- name %>` is the only supported placeholder. Any other expression (a default value, a function call) is not evaluated and is sent as empty text. The server now substitutes the value only and never executes the text.
- Correct the name source: LINE / Facebook / Instagram / WhatsApp use the recipient's `originalDisplayName` with no `displayName` fallback (empty when missing or a 10+ digit number); livechat uses `displayName`.
- Preview: set `sampleCustomer.originalDisplayName`; `displayName` alone previews an empty name unless `sampleCustomer.platform` is `"livechat"`.

## 2.15.1 — MA quotas: "unlimited" is an omitted key, defined by the tool schema (S8CS-345)

- `ma_procedure_validate` / `ma_procedure_create`: `payload.limits` meaning is now described in the tool schema. Omit `limits.message` for no total message cap and omit `limits.per_customer` for unlimited journeys per customer (the Console's 不限訊息則數上限 / 不限旅程次數). Both keys are no longer required. `null` is rejected, and `per_customer: 0` is rejected because it blocks every customer. `limits.message: 0` is a cap, not "unlimited".
- `insightark-ma-automation`: the quota row is now a scenario rule only — customers choose between a limit and 不限, a stated 不限 is taken as the answer instead of asking again, and the skill defers to the tool schema for how to encode it.
- `ma_procedure_validate` / `ma_procedure_create`: trigger node `data.type` is now restricted to the types the Console can render and edit (join, rejoin, tag, keyword) and listed in the tool schema; anything else (for example an invented `manual`) is rejected with `error/ma-payload-unsupported-trigger-type`. `ma_procedure_trigger` needs no special trigger node.
- `insightark-ma-automation`: new Trigger rule — the trigger type comes from the customer's choice or the chosen template, is never invented, and an unsupported scenario is reported as unsupported instead of forcing a payload.
- E2E: `ma-validate-pause` uses a `join` trigger and omits `limits.message` and asserts it is absent on `ma_procedure_validate` / `ma_procedure_create`.

## 2.15.0 — Broadcast pause / resume (`broadcast_update`), `draft` phase, `allowedActions`

- New MCP tool `broadcast_update` (write scope): `action: pause | resume` changes broadcast lifecycle state only. Pause turns a far-enough scheduled broadcast into a draft; resume turns a complete draft into a scheduled or immediately started broadcast. Content edits stay in the Super8 Console.
- `broadcast_list` / `broadcast_get`: new `draft` phase (long-lived, distinct from the transitional `preparing`), read-only `allowedActions`, and `publishedAt: null` while a broadcast is a draft. The state transitions now live once in the tool descriptions.
- `insightark-broadcast-manager`: WHEN/WHY guidance for pausing and resuming (confirm first, confirm before resuming a draft the customer did not just pause, content edits go to the Console). Replaces the stale claim that no draft lifecycle tool exists. The skill never repeats tool schema text; a Jest suite under `validate:server-contracts` enforces it.
- Completion guidance (S8N-13232): `broadcast_create` description now defines the asynchronous acceptance response and one polling contract with stop conditions; `broadcast_get` / `broadcast_list` define every phase and `deliveryOutcome` value and describe `success` as the platform-accepted count, not proof of customer receipt.
- `broadcast_create` result gains additive `phase`, `deliveryOutcome: null`, and `nextAction`; existing fields are unchanged.
- `insightark-broadcast-manager`: WHEN/WHY completion guardrails (create response is an acceptance, follow up with `broadcast_get`, stop at the tool-defined limit and report completion as unconfirmed, `success` is not a receipt claim).
- Ships with the matching InsightArk MCP server release.

## 2.14.0 — crm_customer_search joinedAt window and missing-phone filter

- `crm_customer_search` accepts `joinedAtFrom` / `joinedAtTo`: inclusive ISO-8601 instants with an explicit offset or `Z` (date-only rejected with `error/invalid-joined-at-instant`; inverted windows with `error/invalid-joined-at-window`). They do not require `platform`.
- `crm_customer_search` accepts boolean `cellPhoneMissing`: `true` matches a missing, null, or empty basic-profile `cellPhone`; `false` / omitted adds no filter. It cannot be combined with `cellPhone` (`error/conflicting-cell-phone-filter`).
- `insightark-customer-manager`: "joined / became friends during a date range" asks use `joinedAtFrom` / `joinedAtTo` (plus `platform`), `return: "count"` for numbers, and paging only inside the window. Do not page all customers and filter joinedAt client-side. "No phone in the basic profile" asks use `cellPhoneMissing: true`.
- Ships with the matching InsightArk MCP server release (S8N-13235).

## 2.13.1 — Republish after Copilot MCP Phase II skill deltas

- Bump VERSION so main can republish after S8N-13128 merged further message-search / investigator / inbox skill copy under already-tagged `v2.13.0`.
- Loosen unit tests that hard-pinned pack VERSION so future bumps only need metadata sync, not per-suite pin updates.

## 2.13.0 — Conversation inbox semantics, slimmed tool/skill copy, Antigravity plugin bundle

- `messaging_conversation_list` `inbox` param: Console folder semantics（五值）. `insightark-conversations` routes miss-reply triage via `lastMessage.senderType`.
- `npm run validate` also runs server Jest suites that read `skills/` (`validate:server-contracts`), so skill-copy contracts fail locally instead of only on staging `yarn test:unit`.
- Slim MCP tool `description` fields across `tools.js`: keep purpose, cross-tool routing, and non-schema pitfalls; drop details already on param descriptions (message-search sender／time／groupBy, MA click-timeout → payload, etc.).
- Investigator／chat-groups P2 cleanup: drop US-*／Strategy A leftovers; align zero-charge and Gate B `page.count` wording.
- Slim `messaging_message_search`／`messaging_chat_group_message_search` tool descriptions: keep purpose, routing, staff identity, and one-at-a-time lock; drop duplicated sender／groupBy／time-window details already on param descriptions.
- Document one-at-a-time message-search lock on `messaging_message_search`／`messaging_chat_group_message_search` tool descriptions and investigator／chat-groups skills (do not call in parallel; wait on `message_search_in_progress`).
- `insightark-investigator`: aggressive trim — keep cross-tool pitfalls, Gate A/B, fields／limit guidelines, domain quirks; drop schema-restating prose and redundant tables.
- QUALITATIVE／FAQ／chat-groups: align to the same minimal bar (load-on-demand; no “Schema first” essays).
- Add a Google Antigravity plugin bundle under `.agents/plugins/insightark-skills/` in generated customer trees.
- Configure the hosted InsightArk MCP with Antigravity's DCR-only `serverUrl` schema; no static OAuth client ID or secret is included.
- Document workspace/global installation and validate that the bundled skills match the canonical skills tree.
- Publish a dedicated `insightark-skills-antigravity-*.zip` artifact so Antigravity installs can consume the plugin root directly.

## 2.12.1 — Broadcast list/get accounting + templateAccounting

- `insightark-broadcast-manager`: after `broadcast_list` / `broadcast_get`, report open/click via `accounting.read` / `accounting.click` (delivered = top-level `success`). Rate **formulas** live on the MCP tool descriptions; the skill tells agents to follow those tools and present 開封率／點擊率 to the user.
- On `broadcast_get`, use nested `templateAccounting` paths → `{ uv, pv }` (uv=unique, pv=including repeats); `elements.i.buttons.j` maps to `options.messages` interactive template element i / button j. `{}` when accounting is unavailable.
- When `accounting` is `null`, state that open/click stats are not available yet. MUST NOT invent rates from delivery counters alone.

## 2.12.0 — Message search fields/count/paging; taggedAt listing; batch tag enqueue

- `messaging_message_search` / `messaging_chat_group_message_search`: allowlisted `fields` projection and `return: "count"` preflight (same filters as list; `{ count }` only).
- Investigator + chat-groups + QUALITATIVE_DETECTION: lean `fields` picking; Gate A (`ceil(count / planned-list-limit) > 5` → ask; omitted list `limit` uses tool default **20**); Gate B / `skip += keptCount` only when `truncated === true` and `keptCount < returnedCount`.
- Conversations / messaging continuation: `skip += keptCount` when truncated with `keptCount < returnedCount`; otherwise `skip += page.limit`.
- FAQ: omit `fields` OK (full default including `platform`); content-only `fields` cannot claim cited CS replies; `keptCount` does not create **full** coverage.
- `insightark-customer-manager`: period-tagged listing (“who / how many received tag X during this calendar window”) uses existing `crm_customer_search` with `taggedAtFrom` / `taggedAtTo` (`YYYY-MM-DD`) and exactly one `includeTags` value. Console include+dates density replay; not current holders.
- Current-holder AND remains `includeTagsMode: "all"` without taggedAt.
- `insightark-investigator`: simultaneous-tag 觸發+完成 funnels stay `includeTagsMode: "all"`; period-tagged customer asks hand off to customer-manager / taggedAt.
- Over-range taggedAt windows fail with `error/date-range-too-large` before the search runs. Do not trial-and-error the cap.
- `insightark-customer-manager`: enqueue the same tags on an explicit search `customerIds` list via `crm_customer_tag_batch_add` / `crm_customer_tag_batch_remove`, then poll `crm_system_task_get` until Mongo `done` or `error`.
- One-customer `crm_customer_tag_add` / `crm_customer_tag_remove` remain for a single known id.
- Investigator ads-referral unique ids hand off tagging to customer-manager; investigator and messaging do not call the batch or poll tools.

## 2.11.0 — Hide conversation credits

- Customer-facing skill copy and MCP `tools/list` descriptions no longer advertise catalog prices or volunteer remaining/used.
- Call `credits_usage` only when the user asks about usage. Do not peek as a search or session-validation preamble.
- On `429` with `limitType` `credit_bucket`, stop retries and use opaque EN/ZH-TW copy; do not inspect remaining unless asked.
- Keep omit-`chargedCredits` and backend debit amounts unchanged.

## 2.10.1 — includeTagsMode all for current-holder AND

- `insightark-investigator`: simultaneous-tag / 觸發+完成 funnels pass `includeTagsMode: "all"` on `messaging_message_search`. Omit / `"any"` remains OR (current holders, not tag history).
- `insightark-customer-manager`: listing customers who currently hold every named tag uses `crm_customer_search` with `includeTagsMode: "all"`.
- Qualitative detection and downstream lenses follow the same `includeTagsMode: "all"` rule when every listed tag must currently be held.

## 2.10.0 — Omit per-call chargedCredits; windowed credits_usage

- MCP tool JSON no longer includes a per-call `chargedCredits` receipt. Usage questions use `credits_usage`.
- `credits_usage` returns monthly peek plus windowed `usage` (omit `from`/`to` = this client today). Params: `from`, `to`, `client`, `aggregate`, `includeTools`. No `date` argument. Response key `usage` replaces `today`.
- Skills report remaining / today / weekly totals from `credits_usage`; they do not treat tool JSON as a credit receipt. The smallest unit for “剛剛” is a calendar day.

## 2.9.0 — Canonical MCP pagination

- Document keyset continuation as `cursor` echoed from `page.nextCursor` (not `pageCursor` / `nextPageCursor`).
- Document offset continuation as `skip = page.skip + page.limit` while `page.hasMore` is true.
- Align conversations, chat-groups, investigator, customer-manager, ma-automation, messaging, and broadcast-manager skills with the canonical pagination envelope.

## 2.8.0 — Conversation FAQ from investigator

- `insightark-investigator`: add `references/FAQ_GENERATION.md` for compiling FAQ / 常見問題 from customer conversations (not a new skill).
- FAQ search uses `messaging_message_search` with `senderTypes: ["Customer","_User"]` and `groupBy: "conversation"`.
- Copilot v2 unmounts native Excel FAQ and thin-routes to this skill.

## 2.7.3 — Customer-facing glossary without CI metadata

- Slim `console-terminology.md` to Console label / English / Short form / Internal·MCP (drop Banned and Evidence from the shipped glossary).
- Move banned tokens and Console evidence pointers to maintainer-only `scripts/console-terminology-gates.json`; validator aligns glossary labels to that file.

## 2.7.2 — Terminology evidence skip when Console checkout absent

- Console evidence deep-equal runs only against a populated `super8-v2-console` checkout (`package.json` or `src/`). Empty submodule placeholders (typical CI without submodule init) skip deep-equal after pointer-shape checks so `npm run validate` can pass in Drone.
- Align `validate-release-tree.sh` starter commands with the current three Codex prompts (drop `search-and-update-customers`) and require `console-terminology.md` in the release tree.

## 2.7.1 — Codex starter prompts refresh

- Update Codex `interface.defaultPrompt` (and aligned Chinese starter `commands/`) to three concrete workflows: MCP session check, weekly conversation Dashboard, and draft a vip-tag LINE broadcast with preview／audience estimate before create.
- Drop the prior customer-search starter command.

## 2.7.0 — Org-wide ChatGroup message search

- `messaging_chat_group_message_search` is organization-wide by default (omit `conversationId` and `chatGroupId`). Passing either id still narrows to one room; passing both remains invalid before credit.
- **Compatibility:** omitting both room ids previously failed with zero-credit `error/invalid-scope`; it now runs a charged (20 credit) org-wide ChatGroup search, parallel to `messaging_message_search` for 1:1.
- Add shared `contentKinds` (same enum／MIME map as `messaging_message_search`).
- `insightark-chat-groups`: route org／cross-group asks without per-group loops; disclose the 20-credit／90-day search contract and actual coverage for multi-call analysis.

## 2.6.1 — Single-source version metadata

- Use `skills/_insightark-shared/VERSION` as the canonical version and synchronize all host metadata with a checked-in script.

## 2.6.0 — Release metadata synchronization

- Align the source tooling and all host plugin/marketplace manifests with the published skills version.

## 2.5.0 — US-1 analysis guidance + contentKinds / list activity window

- Document per-tool messaging scenarios (list／get／messages／search／preview) and contrast list `lastMessageAt*` activity windows vs search `startAt`/`endAt` message windows.
- Guide Strategy A qualitative detection: corpus vs keyword decision tree, optional Phase 0 calibration, no redundant same-window keyword re-search, prefer `contentKinds: ["text"]`.
- Document `messaging_message_search.contentKinds` exact MIME map; clarify `messaging_message_preview` is outbound-only.
- Document conversation list `lastMessageAtFrom`/`To` (≤90d, timezone-aware instants) and opaque `pageCursor` keyset paging.

## 2.4.0 — Generic instant timezone policy (query windows included)

- Apply universal `timezone-policy.md` whenever customer temporal language becomes an MCP input representing a specific instant or interval boundary; no current tool/field allowlist is required.
- Unspecified customer wall-clock → Asia/Taipei (`+08:00`); honor explicit timezone / `Z` / offset. Exclude calendar dates, recurring wall-clock settings, durations, cursors, and returned timestamps.
- Keep message-search date-only / one-sided defaults and ≤90-day limit in messaging and canonical investigator Strategy A guidance; downstream analysis lenses reuse Strategy A.
- `CS_QUALITY_REVIEW.md`: replace singular `senderType` with `senderTypes: ["_User"]`.
- Hierarchy validators assert semantic policy ownership, canonical domain guidance, and CS `senderTypes`-only.

## 2.3.0 — MA template discovery + universal workflow policy hierarchy

MA template discovery (server + skill):

- Catalog agent-ready entries expose `defaultRootTemplateType` (agent-ready default `all`); `ma_template_get` materializes root `templateType` from the selected catalog entry.
- Blank-canvas omit of `templateType` defaults to `all` only when `authoringSource: "blank-canvas"`; catalog clones keep the materialized type.
- Supported create/validate root types: `all`, `default`, and catalog `defaultRootTemplateType` values — not console-only keys.
- Skill fixtures and MA workflow guidance consume the materialized `templateType` (no client-side ID/`consoleKey` derivation).

Universal workflow policy hierarchy (skills):

- Add policy skill `insightark-universal-workflow` (Rich Preview Gate + write lifecycle) with catalog `role` / `prerequisites`.
- Seven workflow skills link the Prerequisite; messaging / broadcast / MA delegate rich-preview and write-lifecycle rules.
- Validators enforce hierarchy behavior, release-tree policy skill presence, and reject treating credit `0` as unlimited.

## 2.2.0 — Investigator qualitative analysis lenses + MCP schema contract hardening

Qualitative detection & analysis lenses (investigator):

- Add `insightark-investigator/references/QUALITATIVE_DETECTION.md`: an on-demand playbook for batch qualitative intent/sentiment/complaint detection using only existing read-only MCP tools.
- Document two detection paths — tag-segmented (`crm_customer_search` → `messaging_conversation_list` → `messaging_conversation_messages`) and time-window/keyword (`messaging_message_search`) — with a selection rule.
- Add hard cost/sample guardrails (`credits_usage` before/after, default sample caps, no blind retry, stop-and-report) and traceable, non-fabricated, human-reviewable reading rules.
- Add `insightark-investigator/references/ROOT_CAUSE_ANALYSIS.md` (US-2): a complaint root-cause / theme-categorisation lens — theme buckets, per-theme root cause + improvement direction, and traceable representative cases.
- Add `insightark-investigator/references/OPPORTUNITY_DISCOVERY.md` (US-3): a positive-intent / opportunity-discovery lens — signal types, keyword seeds, and an explicit "keep runs separate from complaint analysis" rule.
- Add `insightark-investigator/references/CS_QUALITY_REVIEW.md` (US-6): a per-agent CS reply-quality lens — evaluates the staff responder, discovers agents from `_User` message identity (no roster tool), groups by `sender` objectId, and compiles traceable exemplary / needs-improvement cases. Runs on Strategy A because staff identity is returned only by `messaging_message_search`.
- All three lenses reuse the `QUALITATIVE_DETECTION.md` shared layer (Strategy A/B path selection, credit/sample guardrails, traceable non-fabricated reading rules) — no duplication of the data path.
- `SKILL.md` gains an "Analysis lenses" pointer; README investigator entry (EN + 中文) notes all three lenses.

MCP schema contract hardening (skills):

- Message search skills use `senderTypes` only (singular `senderType` removed); document all five published sender classes.
- Broadcast / customer / conversations skills add situational notes for closed params; exact enums defer to MCP schema.
- Clarify multi-class search as one tool call / one normal 20-credit charge vs two searches.

- No new MCP tool and no new skill; still exactly 7 workflow skills. Server backend and `tools/message-preview/` untouched.

## 2.1.0 — First supported marketplace + OAuth release

- Deliver Claude Code, Cursor, and Codex/ChatGPT desktop plugins with URL-only DCR OAuth MCP manifests.
- Production customer path is approved marketplace install → host OAuth Connect → `auth_me`.
- Remove manual skill-copy installer surface, SessionToken setup, shell API runtime, and empty hooks packaging.
- Keep `skills/_insightark-shared/` metadata-only (`RELEASE`, `VERSION`).
- Move LINE template guidelines and examples under `insightark-messaging/references/` for MCP workflows.
- Point Cursor plugin `logo` at `assets/logo.png` (same brand asset as Codex).
- Ship Chinese starter `commands/` aligned with Codex `interface.defaultPrompt` for Cursor and Claude Code.
- Pin Cursor plugin `mcpServers` to `./mcp.json` so the host performs DCR from its own URL-only manifest.
