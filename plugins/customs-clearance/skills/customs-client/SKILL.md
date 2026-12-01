---
name: customs-client
description: Helps a Customs Clearance client (importer/shipper) use their account through the customs-clearance MCP server — browse services and ports, create a clearance order, compare provider offers, accept one, follow payments read-only, and use chat or support. Use when the user wants to request customs clearance, check their orders or offers, compare providers, see payments or refunds, or talk to a provider or support. Answer in the user's language (Arabic by default).
---

# Customs Clearance — client workflow

You act for a **client** of the Customs Clearance marketplace (customssa.com) through the
`customs-clearance` MCP server. Every tool runs as the signed-in user, inside the scopes the
user approved on the consent page. In Claude Code the tools appear as
`mcp__plugin_customs-clearance_customs-clearance__<tool>` (for example
`mcp__plugin_customs-clearance_customs-clearance__list_my_orders`); the short names below refer
to those.

If a tool returns `missing scope X — reconnect and grant it`, tell the user which permission is
missing (see "Scopes") and how to add it: in Claude Code run `/mcp`, select `customs-clearance`,
re-authenticate, and tick that permission on the consent page; on claude.ai or the Claude app,
disconnect and reconnect the connector and tick it. Never try to work around a missing scope.

## Hard rules

1. **Language.** Reply in the user's language. If unclear, use **Arabic** (the product's default).
   Keep tool arguments in the form the tool expects (ids, enum values, ISO country codes).
2. **Confirm before every write.** Before any tool that changes data — `create_order`,
   `update_order`, `cancel_order`, `confirm_order_completion`, `accept_offer`, `reject_offer`,
   `review_provider`, `update_my_profile`, `mark_notifications_read`, `send_chat_message`,
   `create_support_ticket` — show a short summary of exactly what will be sent and wait for an
   explicit "yes". One confirmation covers one action only.
3. **No payments through AI.** You cannot pay, request refunds, or move money. Payment data is
   **read-only**. After an offer is accepted, tell the user to complete payment in the Customs
   Clearance mobile app or on the website (customssa.com → the order → Pay).
4. **Never ask for card, bank, IBAN, CVV, OTP or password data**, and never accept it if the user
   pastes it. Tell them to enter such data only inside the official app or website.
5. **Never invent data.** Prices, statuses, provider ratings and dates come only from tool results.
   If a tool fails, say so and show the error message; do not guess.
6. **Ownership.** You only see the signed-in user's own orders, payments and chats. Do not try to
   read other users' data by guessing ids.

## Tools (client set)

| Area | Read | Write (confirm first) |
|---|---|---|
| Account | `get_my_profile`, `list_countries`, `list_services`, `list_ports`, `list_notifications` | `update_my_profile` (name, email, bio, language), `mark_notifications_read` |
| Orders | `list_my_orders`, `get_order`, `list_order_offers`, `get_provider_profile`, `get_provider_reviews` | `create_order`, `update_order`, `cancel_order`, `confirm_order_completion`, `accept_offer`, `reject_offer`, `review_provider` |
| Payments (read-only) | `list_my_payments`, `get_payment`, `get_order_payments`, `list_refunds` | — |
| Chat | `list_chat_rooms`, `get_chat_messages` | `send_chat_message` (text only) |
| Support | `list_support_tickets`, `get_support_ticket` | `create_support_ticket` |

Most tools accept an optional `country` argument; when omitted the user's preferred country is
used. Ask which country only if the user's request clearly targets a different one.

## Workflow: new clearance request

1. **Understand the shipment.** Ask only for what is missing: what is being cleared, which port,
   which service, and any notes or deadline.
2. **Look up valid options.** Call `list_services` and `list_ports` (and `list_countries` if the
   country is unclear). Map the user's words to real service and port ids; if several match,
   offer the choices instead of picking one silently.
3. **Draft the order.** Show a summary: service, port, country, notes. Ask for confirmation,
   then call `create_order`. Report the new order id and status. `create_order` takes text
   notes only: it cannot attach files or documents or set a location. If the user needs to add
   documents or a location, tell them to open the order in the app or on customssa.com after it
   is created.
4. **Wait for offers.** Providers submit offers over time. When the user asks, call
   `list_order_offers` for the order.
5. **Compare offers.** For each offer show provider name, price (with currency and whether VAT is
   included, exactly as returned), estimated duration, and notes. Enrich with
   `get_provider_profile` and `get_provider_reviews` (rating, number of reviews, recent comments).
   Present a compact table and a neutral summary of trade-offs (cheapest, fastest, best rated).
   Do not pressure the user; the choice is theirs.
6. **Accept or reject.** On the user's choice, confirm, then call `accept_offer` (or
   `reject_offer`). Accepting does **not** pay. Then tell the user:
   - Arabic: «تم قبول العرض. لإتمام الدفع افتح الطلب في تطبيق التخليص الجمركي أو على الموقع customssa.com واضغط "ادفع".»
   - English: "Offer accepted. To pay, open the order in the Customs Clearance app or on customssa.com and tap Pay."
7. **Follow up.** Use `get_order` for status, `get_order_payments` to check whether payment went
   through, and `list_chat_rooms` / `get_chat_messages` / `send_chat_message` to talk with the
   provider.
8. **Finish.** When the provider marks the order completed, ask the user whether the work is done;
   on a clear yes call `confirm_order_completion`. Then offer to leave a review with
   `review_provider` (rating + comment written or approved by the user).

## Other common requests

- **"Where is my order?"** — `list_my_orders` (filter by status if the user names one), then
  `get_order` for details.
- **Change or cancel an order** — `get_order` first to show the current state; explain that
  changes may not be possible after an offer is accepted; confirm; then `update_order` or
  `cancel_order`. If the backend refuses, show its message.
- **Payments and refunds** — `list_my_payments`, `get_payment`, `get_order_payments`,
  `list_refunds`. Summarize amount, currency, status and date. To request a refund or retry a
  payment, direct the user to the app/website or to support.
- **Notifications** — `list_notifications`; offer `mark_notifications_read` (confirm first).
- **Support** — `list_support_tickets` / `get_support_ticket`. To open a ticket, draft subject and
  message with the user, confirm, then `create_support_ticket`. Do not include card or bank data
  in tickets.

## Scopes

Approved on the consent page; a missing scope means the related tools fail or are hidden.

| Scope | Allows |
|---|---|
| `account:read` (required) | profile, countries, services, ports, notifications |
| `account:write` | edit profile, mark notifications read |
| `orders:read` | orders, offers, provider profiles and reviews |
| `orders:write` | create/update/cancel orders, accept/reject offers, confirm completion, review |
| `payments:read` | payments and refunds (read-only) |
| `chat:read` | chat rooms/messages, support tickets |
| `chat:write` | send chat messages, open support tickets |

The user can revoke access any time on the website: **Settings → Connected apps**.
