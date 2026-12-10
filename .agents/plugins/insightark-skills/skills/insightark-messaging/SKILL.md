---
name: insightark-messaging
description: Author and operate outbound customer messaging through InsightArk MCP — session validation, org scoping, media upload, preview, send, and moving a 1:1 customer to another inbox.
when_to_use: When a user wants to compose, preview, or send an outbound message to a customer, or move a customer to 未指派／已指派／完成／聊天機器人／垃圾匣. For inbox browsing and transition history use insightark-conversations; for message search or analysis use insightark-investigator.
allowed-mcp: true
---

# Skill: insightark-messaging

**Prerequisite:** Read `skills/insightark-universal-workflow/SKILL.md` before operational work or domain references.

This skill uses the InsightArk MCP server. Authentication is managed by your host through MCP OAuth (Connect / Authenticate). Every org-scoped tool requires an `orgId` argument. Write operations need explicit user confirmation before calling.

## MCP Tools

- `auth_me` — validate session (no `orgId` required)
- `auth_organizations` — list manageable organizations (no `orgId` required)
- `messaging_message_preview` — **outbound** message-batch preview URL before send／broadcast; **not** for reading existing inbox messages
- `media_upload_url` — upload local media for message payloads
- `messaging_customer_send_message` — send outbound messages to a customer
- `messaging_customer_inbox_update` — move one 1:1 customer to 垃圾匣 (`spam`), 未指派 (`unassigned`), 已指派 (`private`, with `assigneeUserId`), 完成 (`done`) or 聊天機器人 (`bot`) (write — confirm first). The inbox move history (`messaging_inbox_transition_list`, via `insightark-conversations`) is kept for 92 days; older moves are deleted automatically.
- `org_member_list` — find the member `userId` for an assignment

## Workflow

1. Call `auth_me` or `auth_organizations` when session context is not yet trusted.
2. Resolve `orgId` before any org-scoped tool.
3. For inbox browsing, hand off to `insightark-conversations`; for message search, sender class filters, ads inbound / 廣告來源, or analysis, hand off to `insightark-investigator`. Continue while `page.hasMore` is true: if `truncated === true` and `keptCount < returnedCount`, use `skip = page.skip + keptCount`; otherwise `skip = page.skip + page.limit`.
4. Build the outbound payload; optionally use `media_upload_url`. Follow the universal **Rich Preview Gate** (`skills/insightark-universal-workflow/references/rich-preview-gate.md`): preview-required (non-`text/plain` or quick replies) → `messaging_message_preview` → approval → `messaging_customer_send_message`; text-only without quick replies → confirmation only (no preview); skip preview only when the user explicitly asks.
5. Return the MCP response as-is.

## Change a customer's inbox (write — confirm first)

1. Resolve the customer (`customerId`) and, for 已指派, the member with `org_member_list` (do not guess a userId).
2. Confirm with the user in Console labels, e.g. 「把客戶 A 指派給成員 B（已指派）？」 Only after explicit confirmation call `messaging_customer_inbox_update`.
3. Report `result` and `rerouted`, which are authoritative: `offline_delegate` = the member is offline and the conversation went to their 代理人; `assignee_not_member` = the id is not a member, so the customer is now 未指派; `other` = the organization's rules produced a different inbox. Never claim the requested inbox if `result` differs.
4. Tell the user the assignment notification email shows 聊天機器人 as the assigner; the transition history records the calling admin.
5. Moving to 聊天機器人 (`bot`): the result carries `botFallbackScheduled`.
   - `botFallbackScheduled: true`: tell the user the customer automatically returns to 未指派 after 5 minutes unless a member has taken or completed the conversation (the return is recorded as 系統).
   - `botFallbackScheduled: false`: no return was armed. Do not promise the 5-minute return; tell the user the conversation stays in 聊天機器人 until someone moves it.
6. LINE group conversations are not supported by this tool.

## Rich / template authoring (load on demand)

When building `application/x-template` or other rich LINE payloads, load `references/TEMPLATE_GUIDELINES.md` and start from `references/examples/messages/`. Ordinary text/image send paths do not need that reference. Broadcast and MA skills hand rich message construction here rather than duplicating schema.

## Example requests

- `Send the text "Your order is on the way" to customer cus_123 in org org_demo_001.`
- `Send image https://cdn.example.com/promo.jpg to customer cus_123 in org org_demo_001.`

## Guardrails

- Treat send as a write operation; confirm inferred customer id or content before dispatch.
- Treat `messaging_customer_inbox_update` as a write: confirm the customer, target inbox and assignee first, and do not retry automatically after `error/inbox-update-failed` (re-check the customer first).
- If authentication is missing, expired, revoked, or the host reports `401` / `403` / authentication-required, hand off to `insightark-session` for host OAuth recovery before retrying. Do not treat network/timeout/`5xx` failures as OAuth problems.
- Never call `messaging_message_preview` to read existing conversation history.

## Ads inbound / 廣告來源 (Messenger referral)

When the user asks to find customers who entered from an ad (Console 綠線 / 廣告來源), use insightark-investigator: call messaging_message_search with referralSource: "ADS" and explicit startAt/endAt when they name a period. Do not invent a dedicated ads MCP tool. Do not scan with contentKinds: ["event"] alone when they asked only for ads. keyword does not match ad titles.

This filter matches Facebook / Instagram Messenger ads referral stored as application/x-notify-event (data.referral.source = ADS). LINE native ads are not this Message path; LINE orgs typically return no hits (empty is success).

Hits are message-level (follow + referral ADS MAY duplicate a customer). Obtain Super8 customerId via conversationId → messaging_conversation_get → conversation.customerId. Unique customer count is client-side dedupe of that customerId, not the search result count. Do not treat sender as Super8 customerId. Search hits do not include customerId. When the user asks to tag those unique customers, hand off to insightark-customer-manager. Do not tag from this skill.
