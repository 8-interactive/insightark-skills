---
name: insightark-broadcast-manager
description: Investigate and operate on broadcast tasks through InsightArk MCP — session validation, org scoping, broadcast create (default preview for rich batches), get, list, and pause/resume of a scheduled broadcast.
when_to_use: When a user wants a single broadcast-oriented workflow that can validate MCP readiness, resolve organization scope, launch a broadcast, inspect one broadcast's progress, or browse recent broadcasts.
allowed-mcp: true
---

# Skill: insightark-broadcast-manager

**Customer language:** This workflow operates Console **群發訊息** (short form 群發). Prefer those labels in customer-facing speech; MCP tool ids remain `broadcast_*`. Synonym routing for customer utterances lives under `insightark-universal-workflow` → `## Synonym routing`.

**Prerequisite:** Read `skills/insightark-universal-workflow/SKILL.md` before operational work or domain references.

This skill uses the InsightArk MCP server. Authentication is managed by your host through MCP OAuth (Connect / Authenticate). Every org-scoped tool requires an `orgId` argument. Write operations need explicit user confirmation before calling.

## MCP Tools

- `auth_me` — validate session (no `orgId` required)
- `auth_organizations` — list manageable organizations (no `orgId` required)
- `broadcast_list` — browse recent broadcast tasks
- `broadcast_get` — get one broadcast's status and progress
- `broadcast_audience_preview` — count a Console-supported dynamic audience; sample is optional
- `crm_tag_list` — compare rough organization tag inventory counts
- `crm_customer_group_list`, `crm_customer_group_get`, `crm_customer_group_members_list` — inspect materialized group snapshots
- `broadcast_create` — create an async broadcast task
- `broadcast_update` — pause a scheduled broadcast into a draft, or resume a draft (see the pause and resume section)
- `messaging_message_preview` — preview message batch before create
- `media_upload_url` — upload local media for message payloads

## Workflow

1. Call `auth_me` or `auth_organizations` when session context is not yet trusted.
2. Resolve `orgId` before any org-scoped tool.
3. Choose one path:
   - **Tag sizing / create** — use `crm_tag_list` for rough comparison of tag inventory (`name`, `count`, `density`, `lastUsed`). Its `count` / `density` are not platform- or policy-filtered sendable audience totals. For a tag-targeted dynamic audience, always call `broadcast_audience_preview` before claiming the sendable count or calling `broadcast_create`; then present its policy-filtered count, confirm, and pass its top-level `previewRef` to `broadcast_create`. Supported dynamic conditions are tag include/exclude, gender, one customer group, all-bound, and inbox. Do not combine a group with another filter; do not use time/density tag clauses or Console-absent filters. For rich / `application/x-template` payloads, hand construction to `insightark-messaging` and its `references/TEMPLATE_GUIDELINES.md` (do not copy schema here); optionally `media_upload_url`. Follow the universal **Rich Preview Gate** (`skills/insightark-universal-workflow/references/rich-preview-gate.md`): preview-required → `messaging_message_preview` → approval → `broadcast_create`; text-only without quick replies → confirmation only; skip preview only when the user explicitly asks. When customer time language becomes the schedule instant, apply `skills/insightark-universal-workflow/references/timezone-policy.md`.
   - **Get** — `broadcast_get`; use `phase`, `deliveryOutcome`, `attention`, and `failureDiagnostics` rather than treating raw `status: done` as delivery success. For 開封/點擊 performance, use `accounting` and (on get) `templateAccounting`.
   - `broadcast_create` returns only an acceptance, never a delivery claim; inspect a later terminal outcome through get or list (see the completion section).
   - **List** — `broadcast_list`, optionally filtered by `status`, `platform`, `createdFrom`, `createdTo`, terminal `deliveryOutcome`, or server-computable `attention: scheduled_overdue`. Continue while `page.hasMore` is true by echoing `page.nextCursor` as `cursor`. Prefer each item’s `accounting` when reporting open/click performance.
4. Return the MCP response as-is. Report a create response as an acceptance, not as proof of delivery. MUST NOT claim other tools return `chargedCredits`.

<!-- schema-separation:start -->
## Pausing and resuming a 群發訊息

This section covers only when and why to use `broadcast_update`. How it works (parameters, rules, failures) is defined by the tool itself, so follow the tool and do not guess.

- **When to pause.** The customer wants to 暫停 or 停止 a scheduled 群發訊息 before it goes out, usually after spotting a mistake in the audience, timing, or copy. Pausing is reversible and deletes nothing.
- **Look before acting.** Read the task with `broadcast_get` before any `broadcast_update` call, and act only when its `allowedActions` includes the action you intend. When `allowedActions` is empty, report the current `phase` to the customer and stop; do not retry or hunt for workarounds.
- **Confirm every write.** Obtain explicit customer confirmation before each `broadcast_update` call, naming the 群發訊息 and the action.
- **After a pause.** Tell the customer the 群發訊息 is now a 草稿 that will not go out until someone resumes it.
- **Content changes belong to the Console.** If the customer wants different message text, audience, or platform, you may pause on request, then hand the editing to the Super8 Console. Never try to change content through MCP.
- **When to resume.** Only when the customer asks to send a 草稿 again. Ask whether it should go out now or at a specific time. For a specific time, show the local time, timezone, and resolved instant per the timezone policy. For now, say plainly that it will go out immediately. In both cases tell the customer how many recipients the draft holds, and call `broadcast_update` only after they confirm.
- **Drafts the customer did not just pause.** When the 草稿 was not paused earlier in this conversation, including one authored in the Console, describe it first (name, platform, recipient count, message content) and get explicit confirmation, because it may be unfinished work.
- **What not to claim.** After a resume, say the 群發訊息 was scheduled or started, not that it was delivered; judge completion afterwards with `broadcast_get` as in the status section. Do not promise that a pause is still possible close to the send time; trust `allowedActions`.
<!-- schema-separation:end -->

<!-- schema-separation:start -->
## Confirming that a 群發訊息 finished

This section covers when and why to follow up after `broadcast_create`; the checking schedule, stop rules, and the meaning of each phase and outcome come from the tool descriptions, so follow those and do not restate them here.

- **A create response is only an acceptance.** It tells you the task was taken in. It is not a delivery claim, so never tell the customer the messages arrived on the strength of it.
- **Follow up only when the customer wants the outcome.** Then use `broadcast_get` and answer from `phase` and `deliveryOutcome` alone. If the customer asks right after creation whether it arrived, call `broadcast_get` first; when the phase is not terminal, say the 群發訊息 is still in progress.
- **Stop where the tool tells you to.** When the tool-defined limit is reached while the 群發訊息 is still going, report the phase and progress you saw, say completion is unconfirmed, and hand off to the Console or support with the `taskId`. Do not call it a failure.
- **A draft or an unrecognised state ends the follow-up.** Report it plainly and let the customer decide.
- **`success` is not a receipt.** Do not say customers received or read a message because of `success`; use `accounting` for open and click claims.
- **Terminal failures** keep the stop-and-ask behaviour of the status section below.
<!-- schema-separation:end -->

<!-- schema-separation:start -->
## Naming a 群發訊息

This section covers when and why to set the 群發訊息名稱. Which values are accepted and what the system uses when no name is given are defined by the `broadcast_create` tool itself, so follow the tool and do not restate them here.

- **The name is part of the confirmation.** The write confirmation before every `broadcast_create` shows the 群發訊息名稱 together with the platform, recipients, content, and send time. The customer later finds this 群發訊息 by that name in the Console list, so it should tell this one apart from the others.
- **Customer gave a name.** Show it in the confirmation and pass it as `name` to `broadcast_create`.
- **Customer gave no name.** Propose a short descriptive 群發訊息名稱 based on its purpose or content (for example the campaign and audience) and ask the customer to confirm or change it; then pass the confirmed name as `name` to `broadcast_create`.
- **Customer declines to name it.** Omit `name` and tell the customer the system will give the 群發訊息名稱 a default that includes its creation time.
- **After creation.** Report the 群發訊息名稱 from the `name` in the acceptance response together with the `taskId`.
- **Server without the parameter.** Pass `name` only when the connected `broadcast_create` declaration offers it. When it does not, omit `name` and tell the customer the 群發訊息名稱 can be changed in the Console afterwards.
<!-- schema-separation:end -->

## Message envelope

For a plain-text message, use the canonical envelope:

`[{ contentType: "text/plain", data: { content: "..." } }]`

For rich templates or quick replies, use `insightark-messaging` and `references/TEMPLATE_GUIDELINES.md`; do not infer their nested fields from this text-only form.

## Status diagnosis

- **Scheduled** — if `attention: scheduled_overdue`, report that it has remained scheduled at least two minutes after `scheduleAt`; this is read-time evidence, not a claimed root cause.
- **Preparing / dispatching** — describe this as audience-resolution work. `dispatching` has no delivery-progress comparison; do not infer a send stall from unchanged counters.
- **Working** — first require `liveProgressAvailable: true`. When asked whether it is progressing, take a snapshot with `broadcast_get` (or a narrowly filtered `broadcast_list`), wait approximately 60 seconds, then read again. If `completed` increased, report both counts and `observedAt` values as evidence of progress. If it did not increase while both snapshots remain working, report `no_progress_observed` as an attention signal only; do not claim a cause. If the phase changed, evaluate the new phase or terminal outcome instead.
- **Terminal** — report `deliveryOutcome`: `delivered`, `done_with_failures`, `no_recipients`, or `delivery_incomplete`. For failures, report `failureDiagnostics.classificationAvailability`, allowlisted aggregate code/category/retryability when present, `unclassifiedFailedCount`, and `taskId` as the support reference. State when classification is unavailable or partial; never expose or infer recipient details, raw provider codes, or provider payloads. An allowlisted normalized code may be looked up in public provider documentation outside this skill.
- **Open / click (`accounting`)** — after a successful `broadcast_list` or `broadcast_get`, when `accounting` is non-null use `accounting.read` (unique opens), `accounting.click` (unique clicks), and top-level `success` as the denominator the tool descriptions name. Compute open/click **rates** only with the formulas on those tools’ MCP descriptions (do not re-derive other denominators). Present results to the user as 開封率／點擊率 percentages where applicable. When `accounting` is `null` (non-done, still sending, or analytics unavailable), state that open/click stats are not available yet. MUST NOT invent open/click rates from `success` / `total` alone.
- **Per-element clicks (get only)** — on `broadcast_get`, use nested `templateAccounting` (empty `{}` when accounting is unavailable). Top-level keys are template ids, `quick`, `share`, or `url*`. Under a template id (or `quick` / `share`), paths such as `elements.0.buttons.0` index into the matching interactive payload in `options.messages` (usually an `application/x-template` / card-like message): `elements.<i>` is the i-th element (0-based), `buttons.<j>` is that element’s j-th button (0-based). Use the message’s button title/label when explaining the click to the user. Each leaf is `{ uv, pv }` — **uv** = unique clicks, **pv** = clicks including repeats. Cite uv/pv when the user asks about individual buttons, URLs, quick replies, or share. Performance numbers are only under `templateAccounting`, not inside `options.messages`. Per-element rate denominators follow the `broadcast_get` tool description.
- **Terminal failure action** — stop and ask for user direction. There is no public resend, cancel, delete, or export tool; `broadcast_update` is the only lifecycle control and covers reversible pause and resume only. Do not automatically create a replacement broadcast; require fresh explicit confirmation before any new `broadcast_create`, and cite `taskId` for Super8 Console/support handoff when useful.

Golden reporting examples are maintained in `references/BROADCAST_STATUS_GOLDEN_CASES.md`.

## Example requests

- `Launch a LINE broadcast in org org_demo_001 with text "Hello <%= name %>" to customers cus_123 and cus_456.`
- `Schedule a Facebook broadcast in org org_demo_001 for 2026-05-12T09:00:00+08:00 with image https://cdn.example.com/promo.jpg to customers cus_789.` (default encoding when the customer did not name a timezone; if they specify UTC or another offset, honor that instead)
- `Show status of broadcast 65f0c8a1b2c3d4e5f6a7b8c9 in org org_demo_001.`
- `List the last 20 broadcasts in org org_demo_001 with status working or scheduled.`

## Constrained parameters (situational)

Exact allowed strings come from the MCP tool schema.

- `broadcast_create.platform` — one platform per task (`line` / `facebook` / `instagram` / `whatsapp` per schema enum). Split multi-platform audiences into separate tasks.
- `broadcast_create.scheduleAt` — future RFC 3339 schedule instant with uppercase `T` / `Z`, seconds, optional fractional seconds, and either `Z` or a colonized `+/-HH:MM` offset. Bare datetimes, date-only values, and basic offsets such as `+0800` are rejected. Follow timezone-policy: unspecified wall-clock → Asia/Taipei (`+08:00`); customer-named timezone / `Z` / offset → honor it. Before create, confirm **customer intent**, **MCP input**, and that the system may **return/store** the equivalent UTC instant.
  For a scheduled confirmation, explicitly show: local date/time, effective timezone, and resolved `scheduleAt` ISO instant. For example: `Send at 2026-07-23 09:00 Asia/Taipei (UTC+08:00); MCP scheduleAt: 2026-07-23T09:00:00+08:00.` The server may persist/return canonical UTC via `.toISOString()`: `2026-07-23T09:00:00+08:00` and `2026-07-23T01:00:00.000Z` are the same instant. This normalization does not change the customer's intended Taipei wall-clock time.
  For immediate delivery, confirm that it will send now and **omit** `scheduleAt`; never supply the current time as an immediate-send substitute. A supplied `scheduleAt` must be strictly future or the server rejects the request.
- `broadcast_list.status` — single token or comma-separated list (e.g. `working,done`). Allowed tokens are listed in the tool description; invalid tokens are rejected at runtime (no scalar `enum` on the param).
- **Facebook / Instagram 24-hour window** — these broadcasts only reach customers who messaged within the last 24 hours, and nothing in the request extends that: message tags are not supported, so never add one to the call or to a message. For a dynamic audience, tell the customer that the previewed count already leaves out everyone outside the window. The exception is a customer group saved as a fixed list or built from an earlier broadcast's results: its count covers every member, and members outside the window fail when the broadcast is sent, so warn that fewer people may receive it. For explicit `customerIds`, warn that recipients outside the window are left out, so the broadcast can reach fewer people than the list. If the customer needs to reach people beyond 24 hours, say plainly that Facebook and Instagram broadcasts cannot do it.
- `media_upload_url.purpose` × `contentType` — match purpose to allowed MIME types from the tool description (image purposes → image MIME; `file` → PDF).

## Guardrails

- Treat broadcast create as a write operation at scale; confirm inferred platform, recipients, or content.
- One platform per broadcast task; split multi-platform audiences.
- Do not default `scheduleAt` to `Z` or a bare datetime when the customer omitted a timezone; use `+08:00` per timezone-policy. Omit `scheduleAt` for immediate sends.
- CustomerGroup counts and member pages are snapshots only. A query group's `updatedAt` is its mutable record timestamp, not proof of the exact materialization time. Always call `broadcast_audience_preview` for a group audience before confirmation or create.
- If authentication is missing, expired, revoked, or the host reports `401` / `403` / authentication-required, hand off to `insightark-session` for host OAuth recovery before retrying. Do not treat network/timeout/`5xx` failures as OAuth problems.
