---
name: microsoft-outlook
description: Reads and manages Microsoft 365 Outlook mail, calendar events and Microsoft Teams chat and channel messages through the Microsoft Graph API, covering authentication with MSAL and delegated permissions such as Mail.Read, Mail.Send, Calendars.ReadWrite and Chat.Read, searching and filtering messages, drafting and sending replies, creating events and finding meeting times, and reading or posting Teams messages. Use when someone asks to "summarize my Outlook inbox", "find emails from a sender", "draft a reply in Outlook", "schedule a meeting", "check my calendar this week", "read a Teams channel", or "use the Graph API for mail".
---

# Microsoft Outlook and Teams (Microsoft Graph)

Work with a user's Outlook mailbox, calendar and Teams messages through Microsoft Graph, with the least permissions needed.

## When to use
- Inbox triage, search and summaries; drafting and sending replies.
- Calendar reads, event creation, and finding meeting times.
- Reading or posting Teams chat and channel messages.

## When not to use
- Tenant administration (users, licenses, policies).
- On-premises Exchange without Graph access, or personal mailboxes the user does not own or have delegated access to.

## Before you start
Check:
1. Account type: work or school (Microsoft Entra ID) or personal Microsoft account. Some APIs (for example Teams) are only for work or school accounts.
2. An app registration in Microsoft Entra admin center with the delegated permissions needed. Many Teams permissions need admin consent; ask the tenant admin.
3. Auth flow: MSAL (`msal` for Python, `@azure/msal-node`) with device code flow for a CLI, or the Microsoft Graph SDK. Tokens go in a secure cache, never printed.
4. What the user approves: read-only by default. Get explicit approval before sending any mail, accepting invites or posting messages.

Email and chat content is personal data. Process it locally and show only what the user needs.

## Workflow
1. **Least privilege.** Request only what the task needs: `Mail.Read` (read), `Mail.ReadWrite` (drafts, moves), `Mail.Send` (send), `Calendars.Read` or `Calendars.ReadWrite`, `Chat.Read` or `ChatMessage.Send`, `ChannelMessage.Read.All` or `ChannelMessage.Send`. Check the Graph permissions reference for each endpoint.
2. **Read mail.**
   - `GET https://graph.microsoft.com/v1.0/me/mailFolders/inbox/messages?$select=subject,from,receivedDateTime,isRead,bodyPreview&$top=50&$orderby=receivedDateTime desc`
   - Filter: `$filter=isRead eq false and receivedDateTime ge 2026-12-01T00:00:00Z`.
   - Search: `GET /me/messages?$search="invoice"` (search cannot be combined with `$orderby`; check the query parameter docs).
   - Follow `@odata.nextLink` for more pages.
   - Body as text: header `Prefer: outlook.body-content-type="text"`.
3. **Draft and send.**
   - Reply draft: `POST /me/messages/{id}/createReply`, then `PATCH` the draft body, then show it to the user.
   - Send after approval: `POST /me/messages/{draftId}/send`, or `POST /me/sendMail` for a new message.
4. **Organize.** `POST /me/messages/{id}/move` with `destinationId`; `PATCH /me/messages/{id}` with `{"isRead": true}` or `categories`.
5. **Calendar.**
   - Range view (expands recurring events): `GET /me/calendarView?startDateTime=2026-12-28T00:00:00&endDateTime=2027-01-03T23:59:59` with header `Prefer: outlook.timezone="Europe/London"`.
   - Create: `POST /me/events` with `subject`, `start` and `end` (`dateTime` plus `timeZone`), `attendees`, and `isOnlineMeeting: true` for a Teams link.
   - Free times: `POST /me/findMeetingTimes` with attendees and constraints, or `POST /me/calendar/getSchedule` for free/busy.
6. **Teams.**
   - Chats: `GET /me/chats`, then `GET /chats/{chat-id}/messages`.
   - Channels: `GET /me/joinedTeams`, `GET /teams/{team-id}/channels`, `GET /teams/{team-id}/channels/{channel-id}/messages`.
   - Post after approval: `POST /chats/{chat-id}/messages` or the channel messages endpoint with `{"body": {"content": "..."}}`.
7. **Throttling.** On HTTP 429, wait for the `Retry-After` seconds. Use `$select` and `$batch` (`POST /$batch`, up to 20 requests) to cut calls.

## Checks / Common mistakes
- Time zones: event times without the `Prefer` header come back in UTC.
- `calendarView` vs `events`: only `calendarView` expands recurring series in a range.
- Never send, delete or post without the user's explicit approval of the final text.
- Shared mailboxes use `/users/{mailbox}/...` and need the right permissions (for example `Mail.Read.Shared`).
- Some Teams message APIs are protected or metered; check the Graph docs before bulk reads.

## Output
- Summaries or tables (sender, subject, date, action needed) without quoting more personal content than needed.
- Drafts shown for approval, then the sent message IDs.
- Created event details with the meeting link.
