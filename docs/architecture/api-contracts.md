# API Contracts

This document defines cross-cutting API contracts for Career Companion. Feature-specific behavior remains in the relevant feature specification or Linear issue.

## Pagination

Collection endpoints should use the shared pagination helpers:

- `getPaginationParams()` — parses and bounds `limit` and `offset`.
- `createPaginatedResponse()` — creates the standard paginated response envelope.
- Canonical implementation: `career-companion-backend/src/utils/pagination.ts`.
- Default and maximum `limit`: 20.
- Do not introduce cursor pagination without an explicit architecture decision.
- **The one exception:** `GET /api/mailbox/threads` (the live Gmail inbox) pages by Gmail's own token. Gmail offers no offsets, and nothing is stored that an offset could count. It takes `pageToken` and answers `{ "items": [], "nextPageToken": null }`; `nextPageToken` is null on the last page. No other endpoint may copy this shape.

Paginated responses use:

```json
{
  "items": [],
  "metadata": {
    "nextOffset": null,
    "limit": 20,
    "offset": 0
  }
}
```

## Authentication and ownership

Authenticated API routes should use `requireAuth`. It refuses a suspended account with 403 `ACCOUNT_SUSPENDED` (18 Nov 2026); only `GET /api/auth/me` and `POST /api/auth/resume-request` use `requireSignedIn`, which lets a suspended account in. Admin routes use `requireAdmin` (see "Admin page and suspension").

User-owned resources must be scoped from the authenticated user identity rather than from a request-supplied `userId`.

Ownership checks must happen before returning or mutating user-owned data, including related evidence such as source emails or submissions.

Canonical examples are in `career-companion-backend/src/middleware/auth.ts` and the application service.

## Sign-in and the page to return to (22 Oct 2026)

- `GET /api/auth/me` answers 401 only when nobody is signed in. The frontend treats every other outcome (no answer, a network error, a 5xx such as a 502 while the free Render server wakes up) as "not known yet" and asks again; it never sends a signed-in user to the sign-in page because the server was slow. See UF-01 in [user flows](../product/user-flows.md).
- `GET /api/auth/connect?returnTo=<path>` (Google sign-in, prod mode only) takes the app page to open after sign-in. The parameter is optional. Only a path inside the app is kept: one `/` first, then printable ASCII with no backslash, so `//host`, `/\host` and full URLs never pass. Anything else becomes `/`. The rule lives in one place, `src/utils/returnPath.ts`, shared with `GET /api/gmail/connect?returnTo=`, which narrows it to mail pages, `/dashboard` and `/welcome` (the first run, 22 Nov 2026). `GET /api/gmail/connect?freeAI=<disclosure version>` (owner decision, 15 Nov 2026) is the free AI agreement of the Connect Gmail button: right after Gmail is saved, a user with no AI provider at all gets the free AI with that consent version, when it is offered and the version is current; anything else turns nothing on. In prod mode it rides through Google in a signed, short-lived cookie. Every successful connect then starts the first sync at once.
- The path is kept in a signed, HttpOnly, SameSite=Lax cookie that lasts 5 minutes, like the sign-in state. `GET /api/auth/callback` checks it again, clears it, and after a successful sign-in redirects to `${FRONTEND_URL}<path>`. A failed sign-in goes to `/login?error=<code>`, with `&next=<path>` added when there was a path other than `/`. Neither ever redirects outside the app.
- The sign-in pages read `next` from their address with the same rule (and never return to a sign-in page): password and test-account sign-in open it afterwards, and the Google button passes it on as `returnTo`.

## Gmail sync summary (17 Nov 2026)

`GET /api/gmail/summary` (schema `GmailSummaryResponseSchema`, `src/contracts/gmail.ts` in the backend) answers the Gmail sync page's "What the app has read" for the signed-in user: `{ days, since, checked, jobMails, notJobMails, waiting, fakeOffers, failed }`. `days` is 30 and `since` is the UTC midnight of the first day; today is included and mails count by the day they arrived. `failed` counts mails of any date the AI could not read (the ones "Every mail it read" offers to retry). Read only; no query parameters.

## AI providers (ADR-0001, 22 Oct 2026)

Schemas: `src/contracts/ai.ts` in the backend. A user can connect several providers, one key each; one is active and does all AI work. No response ever holds a key in any form.

| Endpoint | What it does |
|---|---|
| `GET /api/ai/settings` | The active setup in the top-level fields (provider, models, access, consent, use today, safety limit), and every connected provider in `connections`: the active one first, then the others in the order connected. Each has `provider`, `active`, `state`, `reason`, `modelId`, `failure`, `models`, `verified`, `lastCheckedAt` and `consentCurrent`. |
| `PUT /api/ai/providers/:provider` | Connects a provider, replaces its key or changes its models: `{ apiKey?, models?: { fast?, detailed? }, consentDisclosure?, makeActive? }`. A provider not connected yet needs the key and the current consent. The key and models are verified first; 422 `AI_ACCESS_REJECTED` saves nothing. The first provider, or one connected while nothing is active, becomes active; any other stays inactive unless `makeActive` is true. A model `null` follows the recommended one. Answers the settings with `verification` (`VERIFIED` or `INCONCLUSIVE`) and `verificationFailure`. |
| `POST /api/ai/providers/:provider/activate` | Makes a connected provider the active one; the one it replaces stays connected. Doing it twice changes nothing. Errors: 404 `AI_PROVIDER_NOT_CONNECTED`, 409 `AI_PROVIDER_NOT_READY` (its last check found a key, billing or model problem; `details.reason`), 409 `AI_PROVIDER_UNSUPPORTED`, 409 `AI_SETTINGS_CHANGED` (the setup changed meanwhile; try again). |
| `POST /api/ai/providers/:provider/check` | Checks a connected provider's key and models again. For an inactive provider only its own state changes. Answers with `verification` (`VERIFIED`, `REJECTED` or `INCONCLUSIVE`). 404 `AI_PROVIDER_NOT_CONNECTED`. |
| `DELETE /api/ai/providers/:provider` | Removes the key. For the active provider, `?then=<provider>` makes that connected provider active, and `then=none` (the default) leaves none active, so new mail waits. Removing a provider that is not connected changes nothing. |
| `POST /api/ai/settings/sample-test` | Runs both AI steps on a built-in sample mail with the active provider. 404 `AI_NOT_CONFIGURED` when none is active. |
| `POST /api/ai/waiting/read` | "Read waiting mails now", on the active provider. |
| `GET /api/ai/reading` | The AI reading status: how far the AI is with the user's newest mails, about how long the rest takes, and what it does now (below). |

The old `PUT /api/ai/settings`, `DELETE /api/ai/settings` and `POST /api/ai/settings/check` are gone.

**The free AI (owner decision, 24 Oct 2026; ADR-0001 decision 1).** The catalog provider `career-companion` runs on Career Companion's own OpenRouter key, with GPT-6 Luna for both steps:
- It is in `offeredProviders` only while the server has its key and it is switched on.
- `PUT /api/ai/providers/career-companion` takes only `{ consentDisclosure, makeActive? }`. A key or a model choice is refused with 400 `VALIDATION_ERROR`, and nothing is checked with OpenRouter. It answers `verification: VERIFIED`.
- `POST /api/ai/providers/career-companion/check` answers 409 `AI_PROVIDER_HAS_NO_KEY`. Activate and remove work as for any provider.
- New access reasons (in `access.reason`, `connections[].reason`, `access.pauses[].reason` and the mail `aiStatus.reason`): `FREE_AI_BUSY` (OpenRouter busy or rate limited), `FREE_AI_BUDGET` (Career Companion's credit is used up), `FREE_AI_PROBLEM` (its key was refused or the model is gone) and `FREE_AI_OFF` (switched off). All are state `LIMITED`: they end by themselves, and the user never has to fix them. The first three are one pause shared by every user on the free AI, with no test mail; "Read waiting mails now" does not test it.
- `safetyLimit.callsPerDay` is the free AI's own limit (`AI_FREE_DAILY_CALL_LIMIT`, default 250) while it is active.

**The AI reading status (owner decision, 24 Oct 2026; approved mock `AI-PROGRESS-mock.html`).** `GET /api/ai/reading` is small, so the screens can ask every 5 seconds while mails are read. It only counts rows: no AI call.
- `state`: `NONE` (nothing waits), `READING` (mails are read or wait in line), `PAUSED` (it goes on by itself at `resumesAt`: a model's pause, the free AI's shared pause, or the daily limit), `STOPPED` (no known end and nothing for the user to fix: the free AI's budget or a problem on Career Companion's side, the free AI switched off, or AI paused) or `NEEDS_YOU` (AI not set up, or the user's own key, billing or model).
- `reason` (an access reason, which picks the words), `provider` (the active one) and `model` (the paused or failing model).
- `notDone`, `done` and `total`: the user's batch. It starts at the sync that saved the user's oldest mail not done yet (mails saved more than 2 minutes apart belong to different syncs). A mail that stopped and waits for the user's OK counts as done.
- `inLine`: none of the user's mails is done yet and other users' mails come first. Never another user's numbers.
- `secondsLeft`: the estimate, shown as "about"; null during a pause that holds back part of the mail, in batch mode, or when the line cannot be read. `resumesAt`: when a pause or the daily limit ends.
- `steps`: the newest AI steps of the batch, up to 10, oldest first: `emailId`, `subject`, `step` (`SORTING`, `READING_DETAILS`, `NOT_JOB`, `JOB` or `STOPPED`), the step's `provider` and `model`, and for a job mail its `category`, `companyName` and `jobTitle`, with `at`.
- `jobMails`: how many job mails the batch found, and the newest three (`emailId`, `category`, `companyName`, `jobTitle`; the conversation opens by the mail's ID). With `NONE`, those of the last batch, so "done" names them all.

## Validation

Validate API input at the boundary with Zod.

Reusable request and response schemas belong in the backend repository's `src/contracts/` directory.

Route handlers should not duplicate validation rules that can be represented by a shared contract.

## Error contract

API errors should use the standard envelope:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": {}
  }
}
```

`details` is optional.

Stable error codes should be used where clients may need to distinguish error categories. Common validation and unexpected errors should continue to flow through the central error handler.

## Idempotency and retries

Writes that can be retried and could create duplicate side effects need an explicit idempotency, uniqueness, concurrency, or equivalent domain-level strategy.

Do not add a generic idempotency layer to every endpoint without a demonstrated requirement.

## Privacy

Only persist or expose data required for the product behavior.

Gmail and email-related APIs should avoid exposing raw message bodies, credentials, or unrelated email data when structured job-search information is sufficient.

Email text is returned by exactly one endpoint, `GET /api/mailbox/threads/:threadId`, and only to the signed-in owner of the mailbox. It is fetched from Gmail for that request and never stored, cached or logged. Since 14 Dec 2026 that read also notes the user's own replies in the thread of a job conversation, only their Gmail IDs and sent time, as the sync does. Every `/api/mailbox` response carries `Cache-Control: no-store`. Attachments are always sent as a file download, with the file name taken from Gmail and never from the request.

Ownership checks must happen before disclosing user-owned email-derived information.

## Conversations and mailbox (mail-first walkthrough)

Schemas: `src/contracts/conversation.ts` and `src/contracts/mailbox.ts` in the backend.

| Endpoint | What it does |
|---|---|
| `GET /api/conversations` | One page of job-mail conversations (offset envelope). Filters: `q`, `request` (`open`, `missed`, `replied`, `done`, `none`; since 26 Nov 2026 `open` leaves the missed ones out), `category`, `application` (`any`, `none` or an application ID), `unseen=true`, `sort` (`attention` by default, or `newest`). No email text. |
| `GET /api/conversations/summary` | The Mails page's line "4 mails need you, 2 are past due" (2026-11-03): `?timeZone=<IANA zone>` (a missing or wrong zone is UTC). Answers `{ needsAction, pastDue, missed }`: `needsAction` counts the conversations the `request=open` filter lists (the same query); `missed` those the `request=missed` filter lists (2026-11-26), none of which is in `needsAction`; `pastDue` those whose deadline has passed (a deadline with a time once it is past, a date-only deadline from the next day in the time zone; a fake offer's step never). |
| `GET /api/conversations/:key` | One conversation with what the AI read from each of its emails. `:key` is the Gmail thread ID, or the ID of any email of the conversation. |
| `POST /api/conversations/:key/seen` | Ends the New mark. Safe to repeat. |
| `PATCH /api/conversations/:key/request` | The user's answer to the newest request: `{ emailId, state }` with `DONE` ("I did this") or `OPEN` (Reopen, Ask me again, and "Still open" for a missed request). `emailId` names the request the user saw; a newer request answers 409 `REQUEST_CHANGED`. `DONE` on an ask the user answers by mail answers 409 `CLOSES_BY_ITSELF` (2026-10-25). |
| `POST /api/conversations/:key/reply-draft` | An AI draft of the user's reply (2026-10-25): `{ choice?, hint? }` (a reply choice up to 60 characters, a hint up to 200). Or, to improve what the user wrote (2026-12-01), `{ improve, text }`: `improve` is `better`, `shorter` or `formal`, `text` the reply in the small Markdown set (bold, italic, lists, links), up to 6,000 characters; the two go together and take no choice or hint, else 400. With a choice or a hint (or neither), `files` (2026-12-11, optional) names the files on the reply: up to 5 names of up to 200 characters, so the draft says a file is attached only when it is, and otherwise writes a placeholder such as "[attach your CV]"; a sixth name is 400. Only names go to the AI, never a file. Answers `{ text, doc, model }`: plain text, the rich text editor's structure (Tiptap JSON: paragraphs, line breaks, bullet and numbered lists, bold, italic, underline, links) and the model's name. One AI call toward the daily limit; never stored. Errors: 409 `AI_ACCESS_UNAVAILABLE` (details as for the sample test), 502 `AI_DRAFT_FAILED`, 409 `MAIL_REPLY_NO_RECIPIENT`. |
| `DELETE /api/conversations/:key` | Deletes the conversation from the app (2026-10-26): `{ block?: boolean }`. Its mails keep only Gmail IDs and date, as mail that is not about a job, so a sync does not bring them back; the AI reading, steps, history, agenda items and reply records go. A later mail in the thread still comes in. Answers `{ deleted, blocked }`. Errors: 404, 409 `MAIL_BEING_READ`, 409 `NOT_BLOCKABLE`. Gmail is never changed. |
| `GET /api/conversations/:key/reanalyze` | Reanalyze (19 Nov 2026): `{ run, preview }`. `run`: the newest run that reads this conversation (`state` QUEUED, RUNNING, SAVED or STOPPED; `stopReason`; `conversations`, `saved`, `changed`, `gone`; times), or null. `?preview=1` adds what a new run would read while none is open: `{ conversations, mails, replies, maxReads, readsLeft, reserve, reader, leftOut, unfinishedMails, blocked, retryAt }`. Without it `preview` is null, so a page load does no checks. |
| `POST /api/conversations/:key/reanalyze` | Starts a Reanalyze: `{}`. 202 with the run. 409 with the reason it cannot start: `NOTHING_TO_READ`, `STILL_READING`, `RUN_OPEN`, `REANALYZED_RECENTLY` (`details.retryAt`), `APPLICATION_ARCHIVED`, `TOO_LONG`, `AI_UNAVAILABLE`, `AI_RESERVE`, `GMAIL_DISCONNECTED`. |
| `POST /api/conversations/:key/read-reply-again` | Kept for app copies that have not reloaded since Reanalyze replaced it (19 Nov 2026): the newest reply is read once more. 409 `NOTHING_TO_READ`, 409 `RUN_OPEN` while a Reanalyze runs. |
| `POST /api/conversations/:key/block` | Blocks the company domain of the newest job mail; the conversation stays. Safe to repeat. 409 `NOT_BLOCKABLE` for LinkedIn and shared mail providers (`contracts/blockedSender.ts`). |
| `GET /api/blocked-senders` | The blocked company domains, newest first: `{ items: [{ id, domain, source, createdAt }] }`. Sync skips their new mail before saving anything. |
| `DELETE /api/blocked-senders/:id` | Unblocks. Mail that came while blocked is not fetched. |
| `GET /api/applications/:id/reanalyze`, `POST /api/applications/:id/reanalyze` | As for a conversation, for all the application's conversations (19 Nov 2026): newest first up to 20 mails and replies; ones saved in the last 10 minutes, still being read or too long are left out (`leftOut`). The run is the newest started from this page. 409 `APPLICATION_ARCHIVED` for an archived one. |
| `POST /api/applications/:id/decline` | The answer to "Close the application?" after the user's reply said they no longer want the job (17 Nov 2026): `{ answer: 'CLOSE' \| 'KEEP_OPEN' }`. CLOSE sets `userStatus` to `CLOSED` (as the user's choice) and closes the open steps of its mails; KEEP_OPEN only hides the question. Returns the application. Errors: 404 `NOT_FOUND`, 409 `NO_DECLINE_QUESTION` (nothing asks now). Every application (list, detail, status PATCH) and a conversation's `application` carry `decline` (`{ repliedAt, closesAt }` while the question waits; `closesAt` is null once a job mail arrived after the reply, then it does not close by itself; null otherwise) and `closedAfterDeclineAt` (when it closed after the decline, while that Closed still stands; null otherwise). |
| `DELETE /api/applications/:id` | Deletes an application with its steps, history and agenda items; its mails stay, no longer linked. There is no endpoint to add an application or a follow-up by hand (2026-10-26). |
| `POST /api/conversations/:key/application` | Gives the conversation its application: `{}` (from what the AI read), `{ companyName?, jobTitle? }`, or `{ applicationId }`. Errors: 400 `COMPANY_REQUIRED`, 409 `APPLICATION_CHOICE_REQUIRED` (with `details.candidates`), 409 `CONVERSATION_LINKED`, 409 `CONVERSATION_NOT_LINKABLE`, 409 `APPLICATION_ARCHIVED`, 409 `CAREER_CONTACT` (the conversation's newest typed mail is a career contact, 2026-11-17). Pressing twice never makes two applications. |
| `GET /api/mailbox/threads` | One page of the live Gmail inbox (token paging, see Pagination). Marks the threads that are job-mail conversations. |
| `GET /api/mailbox/threads/:threadId` | One thread read live, with each message's text, labels and attachment names. The user's own messages are included; drafts are not. Also says who a reply from the app would reach: `replyTo` (the newest mail from someone else, its Reply-To when it has one; null when nobody else wrote) and `replyCc` (the other people on that mail, without the user). Since 26 Nov 2026 also `canReply`: false when a reply to `replyTo` would reach nobody (the same rule as a request's `canReply`, here on the live thread, so a Reply-To that names a person counts); the page then offers no reply box. True when `replyTo` is null. An older server sends no `canReply`; the page reads that as true. Since 14 Dec 2026 also `repliesNoted`: how many of the user's replies written in Gmail itself this read noted for the first time (only in a job conversation, as the sync notes them). Above 0 the page reads the app's data again, so the conversation leaves Needs action at once. An older server sends none; the page reads that as 0. |
| `POST /api/mailbox/threads/:threadId/replies` | Sends the user's reply into the thread: `{ replyId, doc?, text?, toAll? }`. `doc` is the rich text editor's structure (2026-10-26; the same Tiptap JSON as a reply draft's `doc`); the server writes the mail's plain text and HTML from it. `text` alone (an older page) sends a plain-text mail; with `doc`, `text` is not used. A link that is not https, http or mailto is sent as plain words. The plain text may hold 20,000 characters. `replyId` is a UUID made by the page for this one reply; the same ID never sends twice. `toAll: true` also sends to `replyCc`, in Cc. The request never names an address. **Files** (2026-12-11): `files` is up to 5 `{ name, data }` from the user's device (`data` in base64; a name up to 200 characters, which loses any folder), `sentFiles` up to 5 `{ messageId, partId }` of files on the user's own sent mail (from `GET /api/mailbox/sent-files`), read again from Gmail at send time. Both together: at most 5 files and 10 MB (`MAIL_FILES_SIZE_LIMIT`). Types by the name's ending: pdf, doc, docx, odt, rtf, txt, png, jpg, jpeg (`MAIL_FILE_TYPES`). Files are held in memory for the send and never stored; logs carry only their count. This route takes a body up to about 14.4 MB (`MAIL_REPLY_BODY_LIMIT`), read only after sign-in and the request limits; a larger one is 413 `PAYLOAD_TOO_LARGE`. The same sent file listed twice is attached once. Errors: 400 `BAD_REQUEST` (an empty or too long reply, or neither `doc` nor `text`; nothing is sent), 400 `MAIL_FILE_NOT_ALLOWED` (a type a reply may not carry), 400 `MAIL_FILES_TOO_MANY`, 413 `MAIL_FILES_TOO_LARGE`, 404 `MAIL_FILE_GONE` (a sent file is no longer in Gmail, or is not on the user's sent mail), 403 `GMAIL_SEND_NOT_ALLOWED`, 409 `MAIL_REPLY_NO_RECIPIENT`, 502 `MAIL_REPLY_UNCONFIRMED` (the mail may have gone out; nothing is sent again by the app). |
| `GET /api/mailbox/messages/:messageId/attachments/:partId` | One attached file, as a download (`application/octet-stream`, `nosniff`). With `?view=1` (2026-12-11) a PDF, PNG or JPEG on the user's own sent mail is sent with its own type and `inline`, so it opens in a browser tab; any other file, and every file from someone else, stays a download. Another `view` value is 400. |
| `GET /api/mailbox/sent-files` | "Sent before" (2026-12-11): the documents (not pictures) on the user's newest 20 sent mails with files, one per name, newest first, at most 10: `{ files: [{ messageId, partId, filename, mimeType, size, sentAt }] }`. Read live from Gmail each time and never stored. |

Mailbox errors: 409 `GMAIL_NOT_CONNECTED`, 404 `NOT_FOUND`, 502 `GMAIL_UNAVAILABLE`, 413 `ATTACHMENT_TOO_LARGE`.

**The whole conversation (owner decisions, 24 Oct 2026):** a conversation's `request` also carries `askKind` (`REPLY_BY_MAIL`, `OUTSIDE_MAIL` or null), `canReply` (false when a reply would reach nobody: a no-reply or system address, or an address whose own mail said that nobody reads replies; see "Reading and linking, second pass" in the email pipeline page), `closedReason`, `closedAt` and `closedByMessageId` (why, when and which mail closed a `DONE` request; null otherwise), and `replyRead` (`WAITING`, `NOT_READ` or, since 17 Nov 2026, `ASKED_BACK` while `REPLIED`; `NOT_ANSWERED` when the AI read the reply and the request is still `OPEN`, or `THEY_ANSWERED` when the user had asked them a question and a mail came after it). `theyAnsweredAt` is when that mail arrived (`THEY_ANSWERED` only; null otherwise). `closedReason` may be `YOU_DECLINED` (the user's reply said no to it; 17 Nov 2026). Each mail's AI read carries `askKind`. `GET /api/conversations/:key` adds `replyChoices` (the newest job mail's, up to three). Since 30 Nov 2026 (owner): `request.text` is the step in the AI's words, a follow-up's too, with no ", then tell them you did"; `request.detail` is the one thing to know besides it (null for a mail read before `extraction/v12` and for a fake offer); and a conversation's `reading` is true while one of its mails still waits for its AI read. See [Email AI pipeline](email-ai-pipeline.md), "The Next step in the AI's words". An application's actions list adds `askKind` and `closedReason`; `PATCH /api/actions/:id` with `COMPLETED` on a step from a reply-by-mail ask answers 409 `CLOSES_BY_ITSELF`.

**Career contact and the "Link to" offer (owner, 2026-11-17):** `category` can be `CAREER_CONTACT` (a person writing about the user's work, not a job; never linked to an application). Every conversation carries `sameCompanyApplications`: `{ id, companyName, jobTitle }[]`, the user's active applications at the same company while `link` is `UNLINKED`; empty when linked, for a career contact, or when the company is unknown. `POST /api/conversations/:key/application` with `{ applicationId }` links to one of them.

**Fake job offers (owner decision, 23 Oct 2026):** a conversation and each mail's AI read carry `fakeOfferWarning: string | null`, the AI's short reason when a mail offers a job and asks for money or bank, card or ID details. When it is set, the conversation's `request.text` is Career Companion's own safe step, "Don't pay. Check this job on the company's own careers site.", with no due date. The sandbox mail result carries the same field. See [Email AI pipeline](email-ai-pipeline.md), "Job offers that ask for money".

**Missed (owner, 26 Nov 2026):** a conversation's `request` carries `missed`: null, or `{ reason, since }` while an `OPEN` request has left Needs action by itself (`reason`: `DEADLINE_PASSED`, `QUIET` or `NO_ANSWER`; the rules are in [email-ai-pipeline.md](email-ai-pipeline.md), "Requests that go stale"). `state` stays `OPEN`: there is no new state value. The same `missed` is on every application action (`GET /api/actions`, `GET /api/applications/:id/actions` and the answer of `PATCH /api/actions/:id`): a missed step is pending but not part of the application's `pendingActionCount`, and `PATCH /api/actions/:id` with `PENDING` on it is "Still open". Each mail of `GET /api/conversations/:key` carries `actionDue` and `followUpDue`: `{ at, precision }` (`DATE` or `DATETIME`) when the app could read the AI's deadline words as a date, else null. Each item of `GET /api/submissions/not-submitted` carries `missed: boolean`.

## Dashboard (27 Oct 2026, reworked 3 Nov 2026)

Schema: `src/contracts/dashboard.ts` in the backend. The rules for every number are in [dashboard.md](../product/dashboard.md).

| Endpoint | What it does |
|---|---|
| `GET /api/dashboard` | The signed-in user's job search in numbers. Query: `period` (`7d`, `30d` by default, `90d`, `all`) and `timeZone` (an IANA zone, as for `/api/workspace/actions`; days and weeks are counted in it, weeks from Monday). One read snapshot; nothing is cached; the AI is never called. 400 for an unknown period or time zone. |

The answer:

- `now`, whatever the period: `newJobMails` `{ count, today }` and `needsAction` `{ count, waitingOverADay, missed }`, counted by the same queries as `GET /api/conversations?unseen=true` and `?request=open` (`missed`, since 26 Nov 2026: the requests `?request=missed` lists, not part of `count`); `interviews` `{ count, next }`, where `next` is null or `{ applicationId, companyName, jobTitle, conversationKey, date (YYYY-MM-DD), time (HH:mm or null) }` from the interview dates the AI read off job mails.
- `totals` (the five numbers for the period and the period before; `previous` is null for `all`), `funnel` and `rates` (each a count with the number it rests on), as before.
- `trend.weeks`: the last 12 weeks, oldest first, each `{ weekStart, applicationsSent, replies, interviews, offers, rejections }`, whatever the period.
- `series`: `{ bucket: 'day' | 'week', points }` over the period (weeks past 120 days); each point `{ start, applicationsSent, replies, interviews, replyMails, interviewMails, rejectionMails, otherMails }`. Applications, replies and interviews add up to `totals.current`.
- `usualReplyDays`: the median days from applied to the first answer, or null.
- `goneQuiet` (count and up to 50 jobs) and `automation` (sites, work modes, coverage), as before. Since 26 Nov 2026 `automation.missed` counts the jobs left for the user more than 7 days ago; they are no longer in `needsYou`.
- `mailbox`: `scanned` and `jobMails`, each `{ total, inPeriod }`, then `notLinked` and `fakeOffers`.

Removed on 3 Nov 2026: `data`, `tips`, `aiTip`, `rightNow`, `rejectedAfter`, `weeks`, `answerSpeed` and `keepingUp`, with the `dashboard-tip-job` queue.

## Push alerts (30 Oct 2026)

Schema: `src/contracts/alerts.ts` in the backend. An alert goes to every device of a user when NorthList makes a new step that needs them (an `ACTION_REQUIRED` or `FOLLOW_UP_REQUIRED` action), with the same checks as the Discord notification: one per step, never twice, none for a snoozed, archived, done or closed step. The message the service worker gets is `{ title, body, url, tag }`: the company, the step, the application's path and the action's id. Mail text is never sent.

**Changed 1 Dec 2026 (owner decision):** an alert is now made per mail, once, when the AI first reads a mail that needs the user (rules in [MVP architecture](mvp-architecture.md), "Mail alerts"). The message is still `{ title, body, url, tag }`: the company (else the sender's name), the step, `/mails/<key>` and `mail-<key>`. The key is the conversation's: the thread id, or the mail id when there is none. When 3 or more conversations go out at once, one message instead: `NorthList`, "3 mails need you: …", `/mails?request=open` and `needs-action`.

| Endpoint | What it does |
|---|---|
| `GET /api/alerts/key` | `{ available, publicKey }`: the public VAPID key a browser needs to turn alerts on, or `available: false` and `null` when the server has no alert keys. |
| `POST /api/alerts/devices` | Turns alerts on for this device: `{ endpoint, keys: { p256dh, auth } }` as `PushSubscription.toJSON()` gives them. The same endpoint again updates its row, also for another user signed in on that device. Then sends the first alert to this device and answers `{ on: true, firstAlertSent }`. Errors: 409 `ALERTS_NOT_AVAILABLE` (no keys), 400 `ALERT_ENDPOINT_NOT_ALLOWED` (not https on a known push service: Google, Mozilla, Apple, Microsoft), 409 `ALERT_DEVICE_GONE` (the push service said the device is gone; nothing is kept). |
| `POST /api/alerts/devices/off` | Turns alerts off for this device: `{ endpoint }`. Removes it only when it belongs to the signed-in user; always `{ on: false }`. |
| `POST /api/alerts/devices/check` | Since 1 Dec 2026. Says whose device this is: `{ endpoint }`, as for off (`CheckAlertDeviceRequestSchema`). Answers `{ state }` (`CheckAlertDeviceResponseSchema`): `mine` (saved for the signed-in user), `other` (saved for another user: the server deletes that row and logs `alerts_device_moved_away`, with nothing that names the other user's endpoint) or `unknown` (not saved). The app sends it once each time it opens with a signed-in user and drops the browser's push address unless the answer is `mine`. |

The request bodies hold the device's keys and are never logged; an endpoint is logged by its host only.

## Admin page and suspension (18 Nov 2026)

Schema: `src/contracts/admin.ts` in the backend. Every `/api/admin` route is for the emails in `ADMIN_EMAILS` only; anyone else, signed in or not, and a suspended admin, gets 404 `NOT_FOUND`. Answers hold account facts and counts, never a mail's text, subject or sender.

| Endpoint | What it does |
|---|---|
| `GET /api/admin` | `AdminOverviewSchema`: `betaUserLimit`, every account newest first (email, name, test account, `self`, sign-up, `lastActiveAt`, Gmail state and last sync, AI provider and own-key problem, daily limits reached today, the account's AI call limit, mails the AI could not read in 24 hours, mails checked in 30 days, mails waiting for the AI now with when the oldest was saved, applications, suspension with its request), `freeAI` (`onServer`: its key is set and `FREE_AI_ENABLED` allows it; `switchedOff`: the owner's switch), the free AI pauses still running, and AI calls of all accounts per UTC day for 14 days. |
| `GET /api/admin/free-ai-money` | `AdminFreeAIMoneySchema`: `OK` with `todayUsd`, `monthUsd`, `limitUsd` and `leftUsd` (both null when the key has no credit limit), from OpenRouter's `GET /api/v1/key` with `FREE_AI_OPENROUTER_KEY` (5-second limit); `NO_KEY` when that key is not set; `UNAVAILABLE` when OpenRouter does not answer or refuses. Never stored. |
| `POST /api/admin/accounts/:id/suspend` | `{ reason }`, 1 to 500 characters, shown to the user. Suspends the account, or changes the reason of one already suspended. Answers `{ account }`. 409 `CANNOT_SUSPEND_SELF` for the admin's own account; 404 for an unknown account. |
| `POST /api/admin/accounts/:id/resume` | Ends the suspension and deletes the reason and the request text. Answers `{ account }`. |
| `POST /api/admin/accounts/:id/read-waiting` | Sends the account's waiting mails to the AI again, as far as its AI can take them now (a pause or a daily limit still holds them, as for the user's own "Read waiting mails now"). Answers `{ account, offered }`, `offered` the mails sent now. 409 `ACCOUNT_SUSPENDED` for a suspended account; 404 for an unknown one. |
| `POST /api/admin/free-ai/retry` | Ends every running pause of the free AI and queues the read of every free AI account with waiting mails (suspended ones left out). Answers `{ accounts }`. 409 `FREE_AI_OFF` while the free AI is off. |
| `POST /api/admin/free-ai/switch` | `{ off: boolean }`. The owner's free AI switch, on top of `FREE_AI_ENABLED`; kept after a restart. Off works like `FREE_AI_ENABLED=false`; on reads the mails that waited. Answers `AdminFreeAISchema` `{ onServer, switchedOff }`. |

Messages (schema `src/contracts/messages.ts`): `GET /api/admin/messages` answers the last 10 sent (`{ id, text, toEmail, sentAt, alertsSent, removedAt }`, `toEmail` null for everyone, `alertsSent` null when no alert was asked for) and `alertDevices`, the devices with alerts on per account. `POST /api/admin/messages` with `{ text, to: 'EVERYONE' | <account id>, alsoAlert }` (text 1 to 500 characters) sends one and answers 201 `{ message }`; 404 for an unknown account. `POST /api/admin/messages/:id/remove` stops showing it and answers `{ message }`. For every signed-in user: `GET /api/messages` answers `{ messages: [{ id, text, sentAt }] }`, the ones still shown to them, newest first, at most 5; `POST /api/messages/:id/dismiss` closes one for them on every device (again changes nothing; 404 for a message they cannot see).

The profile (`GET /api/auth/me`, and the sign-in answers) carries `admin` and `suspension` (`{ suspendedAt, reason, request: { text, sentAt } | null } | null`). `POST /api/auth/resume-request` with `{ text }` (1 to 1,000 characters) saves or replaces a suspended user's request and answers the profile; 409 `NOT_SUSPENDED` when the account is not suspended. The first request of a suspension sends the owner a Discord message without the email or the text.

**First run (owner decision, 22 Nov 2026):** the profile also carries `onboarding`: `{ step }` while the guided first run is open (`step` is one of `welcome`, `gmail`, `install`, `alerts`, `theme`, `tour`, `ai`, `done`), else `null`. Accounts made before it existed were marked done by the migration. `POST /api/auth/onboarding` with `{ step }` saves the step reached (ignored once the run is finished); `POST /api/auth/onboarding/finish` ends it for good. Both use `requireAuth` and answer the profile. See UF-02 in [user flows](../product/user-flows.md).

**Delete account (owner decision, 18 Dec 2026):** `POST /api/auth/delete-account` with `{ email }`, the account's own email typed again (letter case and spaces around it do not count). It uses `requireAuth`, so a suspended account gets 403 `ACCOUNT_SUSPENDED`. It deletes the user and every row of theirs at once, ends their sessions on every device, clears the session cookie and answers `{ deleted: true }`. 400 `EMAIL_MISMATCH` when the email is not the account's (nothing is deleted); 400 `VALIDATION_ERROR` for a wrong body. Schema: `DeleteAccountRequestSchema` in `src/contracts/auth.ts`. Details: [MVP architecture](mvp-architecture.md).

## Get an invite for the release (22 Nov 2026)

Schema: `src/contracts/invites.ts` in the backend. `POST /api/invites` needs no sign-in: `{ email, source, otherSource? }`, `source` one of `FRIEND`, `LINKEDIN`, `X`, `YOUTUBE`, `SEARCH`, `OTHER`; `otherSource` (1 to 100 characters) is needed with `OTHER` and refused otherwise. It answers 200 `{ saved: true }`, also when the email already asked (the first request is kept). 400 `VALIDATION_ERROR` for a wrong body; 429 `TOO_MANY_REQUESTS` past 5 a minute or 20 a day from one network address; 503 `INVITE_LIST_FULL` once 5,000 requests are stored. `GET /api/admin/invites` (admins only, 404 for anyone else) answers `{ invites: [{ email, source, otherSource, createdAt }] }`, newest first.

## Core list (18 Dec 2026)

Schema: `src/contracts/coreList.ts` in the backend. Early users join the owner's core list with one button in the steps before Google's Gmail screen; the owner then writes to them himself, and the app sends them nothing. Both paths need a sign-in (401 `UNAUTHENTICATED` without) and act only on the signed-in account. `GET /api/core-list` answers `{ member, since }`: `since` is when the account joined, `null` while it is not a member. `POST /api/core-list` with `{ member: true | false }` joins or leaves and answers the same shape; joining again keeps the first date, leaving again changes nothing; 400 `VALIDATION_ERROR` for any other body. `GET /api/admin/core-list` (admins only, 404 for anyone else) answers `{ members: [{ email, name, joinedAt }] }`, newest first, then by email. Stored as one nullable time on the account (`users.coreMemberAt`), so deleting the account removes it.

## Verification

Cross-cutting contracts should be verified with focused automated tests where practical, especially:

- ownership isolation;
- standard error responses;
- pagination bounds and response envelopes;
- boundary validation for shared request contracts.

Verification should be independent of chat history so an AI coding agent can discover and validate the contract from the repository documentation.

## Deferred on purpose

- **Rate limiting:** apply domain-specific controls where needed; universal rate limiting is not currently required.
- **Caching:** current API behavior does not require a server-side caching layer.
- **Universal transaction wrapper:** transaction boundaries belong to domain operations rather than every request.
- **Cursor pagination:** offset pagination is sufficient for the current product; cursors require an explicit design decision.
- **Static every-route-has-auth check:** authentication boundaries should be explicit and reviewed without adding a new governance or static-analysis framework.
