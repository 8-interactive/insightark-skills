---
name: insightark-conversations
description: Browse conversation lists and 1:1 inbox transition history (who moved a customer between inboxes, when) with organization scope via InsightArk MCP.
when_to_use: When a user wants to browse or page inbox-style conversations by organization, customer, platform, inbox state, or Customer last-activity window (lastMessageAtFrom/To) with optional cursor, or asks who／what assigned, completed or moved a customer and when (e.g. customers assigned to any member last week).
allowed-mcp: true
---

# Skill: insightark-conversations

**Customer language:** This workflow browses Console **一對一對話** / **對話** inbox lists. Prefer those labels in customer-facing speech; MCP tool ids remain `messaging_conversation_*`.

**Prerequisite:** Read `skills/insightark-universal-workflow/SKILL.md` before operational work or domain references.

This skill uses the InsightArk MCP server. Authentication is managed by your host through MCP OAuth (Connect / Authenticate). Every org-scoped tool requires an `orgId` argument.

## MCP Tools

- `messaging_conversation_list` — list conversations ordered by latest Customer activity (`lastMessageAt`)
- `messaging_conversation_get` — open one conversation summary (requires `orgId`, `conversationId`)
- `messaging_inbox_transition_list` — 1:1 inbox transition history: when, from which inbox to which inbox, and who or what moved the customer (member, 自動旅程, 機器人, AI, system). History is kept for 92 days (older records are deleted automatically); history from before the feature release covers only the 1 month before the release. For an older period, say the records are no longer available instead of reporting "no transitions".
- `org_member_list` — resolve member ids (from transition history) to names; email only when the user asks for it

## Tool usage scenarios

| Tool | Use when | Do not use when |
|---|---|---|
| `messaging_conversation_list` | Inbox triage; “who was active in this period”; page older activity; list a known customer’s conversations | Message-level sentiment／complaint proportions; keyword theme search across the org; organization census or silent／no-inbound customer counts (use `insightark-customer-manager` + `crm_platform_list` then per-platform `crm_customer_search`) |
| `messaging_conversation_get` | You already have a `conversationId` and need a summary | Scanning many conversations |
| `messaging_inbox_transition_list` | 「誰／什麼時候把這位客戶指派／完成／移到聊天機器人」(customer mode with `customerId`, oldest first); 「上週被指派給任何成員的客戶」(organization mode: `atFrom`/`atTo` at most 92 days, `toInbox: ["private"]`, `distinctCustomers: true` for one row per customer) | The current inbox only (use `messaging_conversation_list` `inbox`); LINE group conversations (not covered); periods longer than 92 days in one call (split them) |
| `org_member_list` | Turning `actor.id` / `toAssigneeId` / `fromAssigneeId` member ids into names (`userIds`); ids in `notFoundUserIds` are former members | Listing customers; asking for email without the user requesting it |

For message bodies, keyword evidence, or org-wide time-window **message** analysis, use `insightark-investigator` / `messaging_message_search` (and `messaging_conversation_messages` for one thread).

## Activity window vs message search window

- **List** `lastMessageAtFrom` / `lastMessageAtTo` filter Customer **`lastMessageAt`** (last activity on the conversation).
- **Search** `startAt` / `endAt` filter message **`createdAt`** (what was said in a period).
- For customer calendar language, follow `skills/insightark-universal-workflow/references/timezone-policy.md` (confirm clock boundaries; do not invent midnight).

### Pagination (`cursor`)

- A short returned conversation count does not always mean “no more pages” if hydration skipped rows; trust `page.hasMore` / `page.nextCursor`.

## Inbox transition history

- Console inbox labels in answers: `unassigned` = 未指派, `private` = 已指派 (to a member), `done` = 完成, `bot` = 聊天機器人, `spam` = 垃圾匣.
- `actor.type` human = a member (via `console`, or via `mcp` / `copilot` when an admin used InsightArk); system = automation (`ma` = 自動旅程 with the procedure id, `bot_flow` = 主題聊天機器人, `member_evict` = 成員移除, `inbound` / `unknown` = 系統); ai = AI agents (`ai_bot` / `group_agent` = Super Agent, `center_agent` = 智能調度, `orra` = ORRA).
- Organization mode needs a confirmed period (`atFrom`, optional `atTo`, RFC 3339 with offset; follow the timezone policy). Page with `cursor` while `page.hasMore` is true; a cursor only works with the same filters.
- Items carry ids only. Resolve member ids with `org_member_list` `userIds` (one call for all ids) before naming people; never guess names.
- Rows whose `source` is not `live` are history recorded before the release (see the tool description for their `actor.via` values); a human id on those rows may be the organization owner recorded by the old system.

For miss-reply / unreplied triage, page `messaging_conversation_list` (optionally with activity bounds) and inspect `lastMessage.senderType` (e.g. last activity still `Customer`).

## Workflow

1. Resolve `orgId` from user context or `auth_organizations`.
2. Call `messaging_conversation_list` with supported filters. For “active that day/week”, pass confirmed `lastMessageAtFrom`/`lastMessageAtTo` instants; page with `cursor` when `page.nextCursor` is present.
3. If the user asks to open a specific conversation, call `messaging_conversation_get` with `orgId` + `conversationId` from the list.
3a. For "who moved / assigned / completed" questions, call `messaging_inbox_transition_list` (customer mode or organization mode), then `org_member_list` with the member ids you need to name. To change an inbox, hand off to `insightark-messaging` (`messaging_customer_inbox_update`, confirm first).
4. Return the public conversation list (and optionally one conversation summary) without exposing internal query structure.

## Guardrails

- Stay within the published read-side InsightArk MCP / public schema surface.
- This skill covers **1:1 Customer conversations only**. For LINE ChatGroups (find by group name, analyze group messages), use `insightark-chat-groups` — do **not** treat `messaging_conversation_list` with `platform=line` as group discovery.
- Do **not** describe list results as a full-history inventory of every conversation.
- For **period／year message analysis**, hand off to `insightark-investigator` (or `insightark-chat-groups` for LINE groups).
- Do not assume a conversation id until it is returned by the API.
- If authentication is missing, expired, revoked, or the host reports `401` / `403` / authentication-required, hand off to `insightark-session` for host OAuth recovery before retrying. Do not treat network/timeout/`5xx` failures as OAuth problems.
