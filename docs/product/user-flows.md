# User Flows — Career Companion

> **Status:** Finalized
> **Linear Issue:** COM-4 — Design User Flows
> **Last Updated:** 2026-10-15 (notes where the app differs from UF-02 to UF-05 and §5)

---

## 1. Purpose

This document defines the critical user and system flows for the Career Companion MVP.

The flows describe behavior and outcomes rather than UI screens or implementation details. They establish the expected product behavior before API, data-model, and UX implementation begins.

Career Companion's core job is to turn relevant Gmail recruitment communication into a reliable, actionable representation of the user's job search.

---

## 2. Flow Conventions

Each flow defines:

- **Entry point** — how the flow begins
- **User intent** — what the user is trying to accomplish
- **Main flow** — expected successful path
- **End state** — resulting product state
- **Edge/error states** — important non-happy paths

System-initiated processing may occur without direct user interaction when new or synchronized Gmail messages are available.

---

## 3. Critical MVP Flows

### UF-01 — Sign In

**Opening the app (built 22 Oct 2026, new look 19 Nov 2026):** until the app knows who is signed in, it shows a start-up screen: the moving logo mark (a half sun rises, the list lines draw in and breathe), never the app's shape. It shows from the first moment the page opens, in the saved theme. Then:

- Signed in: the page the user opened.
- Signed out (the server answers 401): the sign-in page at once, with the page asked for kept as `next` (`/login?next=/applications/123`). After signing in, by password, test account or Google, the user lands on that page. A signed-in user who opens `/login?next=…` goes straight there. Only pages inside the app count as `next`.
- No answer, a network error or a 5xx (the free server sleeps when nobody uses it and takes about a minute to wake): the screen keeps asking every 3 seconds. After 5 seconds it says "Waking up the server", that this takes about a minute, and how long it has waited. After 2 minutes the mark stops and turns grey, and the screen says it cannot reach the server, with **Try again**. With no network it says the device is offline, with **Try again**, and asks again by itself when the network is back. A signed-in user is never sent to the sign-in page because the server was slow.

**Entry point:** User opens Career Companion while unauthenticated.

**User intent:** Securely access their Career Companion account.

**Main flow:**

1. User selects **Continue with Google**, the first button on the sign-in page (owner, 3 Nov 2026: only Google creates accounts; "New here? Continuing with Google creates your account."). Above the button (owner, 22 Nov 2026) a yellow warning says Google will show "Google hasn't verified this app" because NorthList is in early beta and not yet verified by Google: choose Advanced, then continue to NorthList. A user who has set a password can instead use the email and password form under "or sign in with email" (see UF-17). "Forgot password?" by the Password label says to continue with Google and set a new password on the Account page. On phones (owner, 15 Nov 2026) Continue with Google is the one main button, the hint reads "New here? This creates your account.", and the email and password form opens in a sheet from "Sign in with email" under it.
2. Career Companion redirects the user to Google authentication.
3. User authenticates with Google.
4. Google returns the authentication result.
5. Career Companion creates or retrieves the user's application account.
6. User is redirected to the authenticated application: the page they asked for before signing in, or Mails.
7. If Gmail is not connected, the product presents the first-run/onboarding path.

**End state:** User is authenticated and can continue onboarding or access the dashboard when setup is already complete.

**Edge/error states:**

- User cancels authentication.
- Google authentication fails.
- Authentication callback is invalid or expired.
- Existing account cannot be loaded.
- Session creation fails.
- Email or password is wrong. The answer is the same for a wrong email and a wrong password.
- Too many wrong tries: sign-in with that email is blocked for up to 15 minutes, and the page says how long.

Career Companion must not treat a failed or cancelled authentication as a successful sign-in.

---

### UF-02 — First-Run / Onboarding

> **Guided first run (owner decision, 22 Nov 2026; approved mock `POSTS-SPACES-mock/northlist.html`):** it replaces the 15 Nov "no tour, checklist or pop-up" choice. Before 22 Nov there was no first-run screen.

**Entry point:** A new account signs in for the first time. Accounts made before 22 Nov 2026 never see it (the migration marked them done).

**User intent:** Set NorthList up in about two minutes and see how it works.

**Main flow:** full screen at `/welcome`, one step per screen, a progress line, Back on every step and Skip on every optional one. Laptop: words left, a big moving picture right. Phone: the phone app in a small iPhone, half shown, words below.

1. **Welcome.**
2. **Connect Gmail** (optional, can be skipped): the same button and grey free AI line as UF-03; back from Google the first sync and the reading start at once and the step shows them.
3. **Install** (only where the browser can install: Chrome and Edge open their own install box; iPhone and iPad show the Share › Add to Home Screen steps; since 1 Dec 2026 they start "Tap ⋯, then Share, then Add to Home Screen", as iOS 26 Safari puts Share under ⋯). Skip counts as the install card's "Not now".
4. **Alerts** (only where the server has alert keys and the browser can show alerts): "Turn on alerts", the same switch as the Account page; on iPhone outside the Home Screen app it says to add NorthList to the Home Screen first. Since 1 Dec 2026, a device whose alerts stopped shows here as off.
5. **Theme:** System, Light or Dark; the real setting, the whole screen switches.
6. **How it works:** four cards (Mails, Applications, Dashboard, Reply with AI), each with a moving picture.
7. **Your AI** (optional): NorthList Apply in Antigravity (chosen first, "Recommended"), Claude Code or Codex. Four steps tick by themselves: getting the folder, opening it, copying the setup prompt (UF-11; the token is made on Copy), and the token's first use. On a phone: "Do this on your laptop".
8. **Done:** with Gmail, the AI reading card and a live list of the mails it reads (same words as the Dashboard's reading card); without, "Connect Gmail now". **Open Dashboard** ends the first run.

**End state:** The first run is finished for good. Every choice stays changeable in Settings, Gmail sync, Account and Automation.

**Edge/error states:**

- The user leaves halfway: the server keeps the step reached, and the next sign-in, on any device, continues there (a step this device cannot do moves on to the next one).
- Gmail authorization is denied: the user is back on the Gmail step and can try again or skip.
- Any other page opened while the first run is open leads back to it.

---

### UF-03 — Connect Gmail and Perform Initial Sync

**Entry point:** Authenticated user chooses to connect Gmail during onboarding or later.

**User intent:** Allow Career Companion to access the Gmail data required to understand their job search.

**Main flow:**

1. User chooses to connect Gmail.
2. Career Companion requests the minimum required Google/Gmail permissions: reading mail, and sending the replies the user writes in the app (UF-16).
3. User grants consent.
4. Career Companion securely stores the authorization required for future Gmail access.
5. Career Companion starts the initial synchronization. *(2026-10-15: connecting did not start a sync. Owner decision, 15 Nov 2026: connecting starts the first sync at once, with no button; a new connection's first sync reads 7 days back, and the user can choose 1, 14 or 30 instead.)*
6. Gmail messages are retrieved in manageable batches.
7. Relevant messages are identified for job-search processing.
8. Relevant messages enter the AI processing pipeline.
9. Structured job-search information is persisted.
10. User is shown sync progress/state.
11. Initial synchronization completes.
12. User can view the resulting dashboard and tracked applications.

**End state:** Gmail is connected and the available job-search data has been synchronized and processed to the extent supported by the MVP.

**Edge/error states:**

- User denies Gmail permissions.
- Gmail authorization expires or is revoked.
- Gmail API is unavailable or rate-limited.
- Initial sync partially fails.
- A message cannot be retrieved or parsed.
- Processing fails for individual messages.
- Sync is interrupted and must resume without duplicating already processed messages.

A partial sync must not be represented as a fully completed sync.

> **Gmail sync page (owner decision, 17 Nov 2026; approved mock `GMAIL-SUMMARY-mock/`):** the page shows information, not every mail. Top to bottom: the account, last and next sync and the look-back, as before; "What the app has read", last 30 days by the day each mail arrived: mails checked, job mails, not job mails and fake offers caught, with "N mails are still waiting for the AI" only when some wait; a yellow line "N mails could not be read by the AI. See them" only when some did; "See every mail it read"; "How your mail is read": Gmail access (read, and send only when the user presses Send; "only read" for a connection made for reading only), which mail (the inbox, from the look-back, then about once an hour; Promotions, Social and Spam skipped without the AI, except LinkedIn under Social), what goes to the AI to sort each mail (sender, subject, labels and Gmail's preview, up to 1,000 characters), what more for job mails (the text, first 8,000 characters; the new text of the user's own reply, up to 4,000), what is kept (other mail: only Gmail's id and date, 35 days) and which AI reads it (the free AI, the user's own key, or none yet), then the privacy policy link. Every mail it read has its own page, `/gmail/mails`, with Retry and Change link as before, and the AI notice above it. Phones use the Settings tab's grouped rows.

---

### UF-04 — Ongoing Email Sync

**Entry point:** Gmail is connected and new or changed Gmail messages become available after initial synchronization.

**User intent:** Keep the Career Companion job-search state current without manually re-running a full sync.

**Main flow:**

1. Career Companion detects new or changed Gmail messages.
2. New messages enter the same relevance and AI processing pipeline used for synchronized messages.
3. Relevant messages update applications, timelines, and actions when appropriate.
4. Processing results are persisted.
5. The dashboard reflects the updated job-search state.

**End state:** New relevant Gmail activity is incorporated into Career Companion without requiring a full manual resynchronization.

**Edge/error states:**

- Gmail authorization has been revoked or expired.
- Gmail service is unavailable or rate-limited.
- New-message detection is delayed.
- A message is discovered more than once.
- Individual messages fail processing while other messages continue.
- Sync/retry processing is interrupted.

The flow defines the required product behavior; the underlying mechanism for detecting new Gmail messages is an architecture decision for a later phase.

> **AI reading status (owner decision, 2026-10-24; approved mock `AI-PROGRESS-mock.html`):** while new mails wait or are read, the bottom of the side menu says so: "Reading your new mails", "12 of 50 done · about 4 min left" and one thin bar. Under the bar, the AI's step for every mail ("GPT-6 Luna · Is it a job mail?" with the subject, then "Not a job mail" or what it found), and "Job mails found" with the newest three; a click opens the mail. A small arrow minimizes that part. "Waiting in line" when other users' mails come first. A pause or the daily limit says when reading goes on; the free AI stopped offers "Connect your own key"; a key problem offers "Fix it on AI providers"; with no AI, "38 new mails wait for AI" and "Choose how they're read". When the last mail is done: "Done reading your new mails" for 5 seconds, then it hides. The collapsed menu shows one icon; phones show one cell in the top bar that opens the same status.

> **Built (2026-10-15):** new mail is found by a sync, not detected as it arrives. A sync runs when the user presses Sync Now and by itself every hour, on the hour, India time (owner decision, 2026-10-24; it was twice a day, at 00:00 and 18:00, until then; backend `services/gmailSchedule.ts`). A time missed while the server was off is caught up when it starts. On a server that sleeps when idle (Render's free plan), an outside check calls `/health` every 10 minutes to keep it awake.

---

### UF-05 — Process a Job-Related Email with AI

**Entry point:** A new or synchronized Gmail message is available for processing.

**User intent:** No direct user intent is required; the system converts unstructured recruitment communication into structured job-search information.

**Main flow:**

1. Career Companion receives or discovers a Gmail message.
2. The message is checked for job-search relevance.
3. Relevant messages are classified into an MVP-supported category such as Recruiter, Interview, Assessment, Offer, Rejection, or Follow-up.
4. AI extracts useful structured information from the message.
5. AI generates a concise summary when appropriate.
6. AI determines whether the message requires user action.
7. If action is required, the required action and relevant deadline/date are extracted when available.
8. The message is matched to an existing application when evidence supports that match; otherwise it may contribute to a new application candidate. *(2026-10-15: mail never creates an application by itself. An unmatched job mail waits on the Mails page, where the user creates its application in one click, UF-15.)*
9. Application state and timeline information are updated when the message represents a meaningful recruitment event.
10. Processing result is persisted.

**End state:** The email has either been safely ignored as non-relevant or converted into structured job-search information.

**Edge/error states:**

- AI classification fails.
- AI returns invalid or incomplete structured output.
- Email content is malformed or unusable.
- The message is ambiguous between categories.
- No reliable application match exists.
- Multiple applications appear to match.
- The same message is processed more than once.
- AI processing is temporarily unavailable.

Invalid AI output must not silently overwrite reliable existing application information.

**Application matching principle:** Matching should use stable evidence available from the message and existing application records, such as normalized company, role, sender/domain, relevant identifiers, and temporal/contextual signals. When evidence is insufficient or conflicting, the system should preserve the ambiguity rather than silently attaching the message to the wrong application. Detailed matching logic belongs to the data/AI design phase.

---

### UF-06 — View Job Search Dashboard

> **Changed 2026-11-21 (owner, phones only):** Today shows everything on the page. "Needs you" is three tiles (mails to act on, new job mails, interviews coming up); "Your progress" has a small period pill on its heading, the five numbers with their change, Over time and job mails per day, the mailbox numbers and what works best. "Gone quiet" and "From applied to offer" are laptop only. The Charts and rates page is gone: `/dashboard/charts` sends to `/dashboard` with the period kept. The note of 2026-11-18 below is history.
>
> **Changed 2026-11-18 (owner, phones only; approved local mock `PHONE-LINEAR-mock/`):** on phones the Dashboard tab is **Today**: "Needs you" rows with counts (mails to act on, new job mails, interviews coming up, jobs gone quiet), the period's four numbers in one line, and a **Charts and rates** row. Charts and rates (`/dashboard/charts`) holds the period picker and every chart and rate; Today follows the period picked there after Back. **Gone quiet** opens Charts and rates at its list of quiet jobs. Laptops keep the whole Dashboard on one page; the menu still calls it Dashboard.
>
> **Changed 2026-10-27 (owner):** the Dashboard is built and is the page the user lands on, first in the menu. It shows the job search in numbers, as described in [dashboard.md](dashboard.md); to-dos and mails stay on the Mails page (UF-14). The Agenda still shows "Coming soon"; until it is built, each interview and assessment date is shown on its mail.
>
> **Changed 2026-10-11:** the Mails page (UF-14) became the page the user lands on, and the Dashboard showed "Coming soon". The text below is the original flow, kept for history; its edge states still apply.

**Entry point:** Authenticated user with available job-search data opens the dashboard.

**User intent:** Quickly understand the current state of their job search without manually reviewing Gmail.

**Main flow:**

1. User opens the dashboard.
2. Career Companion loads tracked applications and recent relevant activity.
3. Dashboard presents current application states.
4. Dashboard surfaces items requiring action.
5. Dashboard surfaces upcoming interviews and pending assessments when available.
6. Dashboard surfaces recent important recruiter/application communication.
7. User can select an application or actionable item for more detail.

**End state:** User has a consolidated view of what has happened, what is active, and what requires attention.

**Edge/error states:**

- No Gmail connection exists.
- Sync is still in progress.
- No job-related emails have been found.
- Some application data is incomplete.
- Dashboard data cannot be loaded.
- Individual records fail to load while the rest of the dashboard remains available.

The dashboard should distinguish **no data**, **data still processing**, and **data failed to load** rather than presenting them as the same state.

---

### UF-07 — View Application and Timeline

**Entry point:** User selects an application from the dashboard.

**User intent:** Understand the current state and known history of a specific application.

**MVP boundary:** Application detail and timeline are included because understanding application state and recruitment history is part of the product's core value. Advanced editing, analytics, and complex search/filter experiences are outside this flow.

**Main flow:**

1. User opens an application.
2. Career Companion displays available structured job details.
3. Current application status is shown.
4. Relevant recruitment events are displayed chronologically.
5. Associated email/event evidence is represented in the timeline when available.
6. Pending actions, interviews, assessments, offers, or rejection information are surfaced when applicable.
7. User can navigate back to the dashboard.

**End state:** User understands the current application state and its known history.

**Edge/error states:**

- Application contains incomplete extracted information.
- Timeline contains events with uncertain dates.
- An email cannot be loaded or is no longer available from Gmail.
- Conflicting evidence suggests different application states.
- Application data cannot be loaded.

The system should preserve uncertainty rather than invent missing application details.

**Implemented behavior (Sprint 6, 2026-10-02):** list and detail show one effective status with its source ("Set by you", "Inferred by AI", or a neutral "Status unknown"), plus "AI suggests …" when AI disagrees. The timeline is listed in the order the app recorded events. Each entry shows "Recorded" time; when an owned source email exists it shows its subject, sender and a separate "Email date" (or "Email date unknown"), otherwise "Source email unavailable". AI state changes are labelled "AI status" (no arrow when unchanged) and description/provenance are labelled "AI interpretation (not verified source text)". All metadata renders as text. Application, history and actions load, fail and retry independently; a history or action failure never blocks status editing. Event occurrence dates, agenda and Gmail deep links from history are not provided.

**Changed 2026-10-11:** the application page also lists the application's conversations, and each mail in the timeline has an "Open mail" link to the mail's details page (UF-16).

---

### UF-08 — Review and Act on Required Follow-up

**Entry point:** AI identifies that a job-related communication requires user action, or identifies a follow-up opportunity.

**User intent:** Understand what needs to be done next and avoid missing recruitment actions.

**Main flow:**

1. Career Companion creates or updates an actionable item from relevant communication.
2. The action is surfaced on the Mails page (UF-14), whether or not the mail has an application yet, and on the application.
3. User opens the action.
4. User sees the reason for the action and available deadline/date information.
5. User reviews the associated application/email context.
6. User marks the action as completed or dismissed.
7. Career Companion updates the action state.

**End state:** The user has either completed or intentionally dismissed the surfaced action, and the product reflects that state.

**Edge/error states:**

- Action has no reliable deadline.
- AI incorrectly identifies an action.
- Action becomes obsolete because a later email changes the application state.
- Duplicate actions are generated from multiple related emails.
- Action cannot be updated.

Actions should remain traceable to the underlying job-search evidence that caused them.

---

### UF-09 — Manually Correct Application Status

**Entry point:** User determines that the current application status is incorrect or no longer reflects reality.

**User intent:** Correct the application state while preserving the distinction between automated inference and user-confirmed information.

**Main flow:**

1. User opens the relevant application.
2. User reviews the current status and available evidence.
3. User chooses to correct the status.
4. User selects the intended valid MVP status.
5. Career Companion records the user-confirmed status and the fact that it was manually changed.
6. The application reflects the corrected status.
7. Existing email/timeline evidence remains available rather than being deleted or rewritten.

**End state:** The application reflects the user's explicit correction while retaining historical evidence and provenance.

**Edge/error states:**

- User attempts to select an invalid/unsupported status.
- Status update fails.
- Later AI processing produces conflicting evidence.
- Multiple users/devices attempt updates concurrently.

User-confirmed status must not be silently overwritten by subsequent AI processing. Detailed status precedence and transition rules belong to the data/domain design phase.

**Changed 2026-11-18 (owner, phones; approved local mock `PHONE-LINEAR-mock/`):** on a phone the status is a pill in the facts card at the top of the application page **and of a job mail's page**. A tap opens the Status sheet: the seven statuses with their rings, a tick on the current one, "Use the AI's status", and who set it ("Set by you · Nov 18"). Picking one closes the sheet and saves it at once, with the same save as before; on a mail's page a note about the change shows under the facts card. Laptops keep the status drop-down.

**Implemented behavior (Sprint 6, 2026-10-02):** "Change status" on the application detail opens an inline editor offering the seven statuses and "Use AI status (clear my status)". The editor explains that clearing uses the latest stored AI status without rerunning AI, and that a status change does not complete actions or send notifications. Opening the editor freezes the application, draft and base revision; background refresh may show "This status changed after you started editing" but never changes the draft or its revision.

- **Save** sends the frozen revision once; duplicate clicks are blocked and the request is never retried automatically. Success closes the editor, announces "Status saved." and returns focus.
- **409 conflict** keeps the draft and shows the current status. Only "Use current version" captures the new revision before another deliberate save.
- **Timeout, lost response, 5xx or malformed success** may have committed: the app re-reads the application and asks the user to review it. If that read fails, "Save outcome unknown" stays visible and Save stays disabled until "Retry loading status" succeeds. No path resends the PATCH with a fresh revision.
- **400** keeps the draft editable; **404** marks the application unavailable; **401** follows the normal login recovery.
- A malformed application response shows a recoverable load error and disables editing; retained earlier data is labelled as not refreshed. Navigating away during a save applies the result only to the original application.
- **No manual entry (owner, 2026-10-26):** applications come from mails ("Create application" on a conversation) and the automation link, and to-dos from mails. There is no "Add application" and no "Add follow-up"; follow-ups saved before keep Complete, Snooze and Dismiss.

### UF-10 — Connect AI Providers and Choose the Active One (ADR-0001)

**Entry point:** "AI providers" in the navigation, or the AI notice on the Mails page and Gmail page ("AI is not set up", a key or billing problem, or a pause).

Owner decision, 22 Oct 2026: a user can connect several providers, one key each. One is active and reads the mail. Approved mock board "AI providers: several connected, one active".

**User intent:** Let Career Companion read job emails with the user's own AI account, or with Career Companion's free AI, knowing what is sent and what it costs.

Owner decision, 24 Oct 2026 (approved mock `FREE-AI-mock.html`): the free AI, below.

**Main flow:**

1. With nothing connected, the page shows a card per offered provider: name, "Free tier available" or "Paid API billing", a short note. The page notes that an app subscription is not an API key. Later, "Connect a provider" in the header opens a list of the offered providers, with the connected ones marked "Connected".
2. The connect dialog's steps link to the provider's key and billing pages. A paid-only provider says so before the key is pasted.
3. User pastes the key into a password field that is never prefilled.
4. The dialog names the recommended models; they can be changed on the page afterwards.
5. The dialog states exactly what is sent. The user confirms consent for this provider.
6. With another provider active, a box "Make <name> active now" is unticked by default. With none active, the new provider becomes active by itself.
7. **Connect and verify:** a content-free check with the provider.
   - **Verified:** saved; when it is active, waiting emails resume.
   - **Rejected:** nothing saved; the provider-specific cause and one fix are shown, and the key field is cleared.
   - **Inconclusive:** saved, shown as not yet confirmed.
8. Optional: "Try a sample email" runs both AI steps with the active provider on a built-in example email, never the user's mail, and shows the result. It costs a few tokens and is not stored.

**End state:** "Reads your mail now" shows the active provider (tags Active and its state, the key line, "Check key", "Replace key", "Remove") and its two models. "Other connected providers" lists the rest with "Make active". "Use today" shows Career Companion's own counts and safety limit, for all providers together.

**More flows:**

- **Change a model:** a drop-down per role on the active provider, with the recommended model first. The new model is checked with the saved key and saved at once ("Saved. New mails use …"); a model the key cannot use changes nothing.
- **Replace a key:** a small dialog with only the key field. The saved key keeps working until the new one is verified.
- **Make another provider active:** "Use <name> for new mails?" names its models, says that mails already read stay as they are and waiting mails go to it, and that the old provider stays connected. A provider whose last check found a key problem cannot be made active.

**Edge/error states:**

- **Switching provider** never happens by itself. When the active provider has a key or billing problem and another connected provider is ready, the notice offers "Use <other> instead", which opens the same confirm. Completed emails are not reprocessed and keep their own provenance.
- **Remove** deletes that provider's key; processed data stays. For the active provider it asks which connected provider reads new mail next, or "No provider: new mails wait". With no provider active, the page says so and new emails wait.
- **Needs attention** (key rejected, billing or permission, model unavailable, key unreadable) or **Limited** (provider rate limit or outage, Career Companion's daily safety limit, paused): emails wait as `PENDING`, shown as "Waiting for AI". They resume after the fix. After a provider pause they are read by themselves when the pause ends, and the notice offers **Read waiting mails now** for a new try at once. It sends 1 waiting mail first, as a test, and the others follow only if it works. A test that is still busy does not make the pause longer. A busy model is shown as busy ("Gemini 3.8 Flash is busy right now"), not as a limit on the user's account.
- **The free AI** (owner decision, 24 Oct 2026; ADR-0001 decision 1):
  - **New user** (owner decision, 15 Nov 2026, replaces "no automatic start"): while the free AI is offered and the user has no AI provider, every "Connect Gmail" button (the Dashboard's welcome card and the Gmail sync page) says under it "Your job mails are read by NorthList's free AI, through OpenRouter." with "What is sent", which shows the same facts as the confirm dialog, read only. Pressing the button is the agreement: the free AI becomes the provider that reads the mail, the first sync starts at once, and the user comes back to the Dashboard, which shows "Getting your mails from Gmail", then "The AI is reading your mails · 12 of 40 done · … · read by NorthList free AI". One tap goes straight to Google. Nothing switches for a user who already has a provider, connected or saved.
  - **Without the free AI** (switched off or not offered): right after connecting Gmail, a user with no AI provider is taken to this page. It says "Gmail is connected. One more step: choose how your mails are read." and shows two choices: "Use your own AI key" (Recommended) and "Career Companion free AI" (free, runs on OpenRouter, shared by everyone, so it can be slow sometimes; about 200 mails a day). The Dashboard shows the Mails page's AI line while mails wait for AI.
  - **Connect it:** "Connect" opens "Use Career Companion free AI?": what is sent, who reads it (OpenRouter on Career Companion's account, GPT-6 Luna on servers that keep nothing), that it is shared and can pause, the daily limit of about 200 mails, and that it pauses if the free budget runs out. "Use free AI" stays off until the user ticks "I agree". It becomes the provider that reads the mail; one connected before stays connected.
  - **While it reads:** "Reads your mail now" shows Career Companion free AI with the tags Active and Free, GPT-6 Luna for both steps ("Fixed on the free AI"), no key buttons and no model drop-downs, only "Remove". A banner says it is shared by everyone, so it can be slower and sometimes pauses for a few minutes, and offers "Connect your own key".
  - **When it pauses** (one pause for everyone on it): busy ("The free AI is busy right now." with the time it reads again by itself), the free budget used up, or a problem on Career Companion's side (the owner is told; nothing for the user to do), or switched off. Each says the waiting mails are not lost and offers "Connect your own key". There is no "Read waiting mails now" for it.
  - **As a backup** (owner decision, 24 Oct 2026; approved mock `AI-BACKUP-mock.html`): while the user's own key reads the mail, "Other connected providers" lists Career Companion free AI with "Add as backup" until it is added. The confirm is titled "Add Career Companion free AI?", with the same notices and "I agree" tick, and an unticked box "Make Career Companion free AI active now. It then reads new mails instead of <the active provider>." "Add free AI" only adds it: the note says "Career Companion free AI is added. <the active provider> still reads your mail." and it is listed with "Make active". With the box ticked, the button says "Use free AI" and it reads the mail at once.
  - **When the user's own key fails,** the notice also offers "Use Career Companion free AI instead". Without the free AI added, it opens the same confirm; with it added as a backup, it opens "Make active". Nothing switches by itself.
  - Connected but not active, it is listed under "Other connected providers" like any provider, with "Make active" and only "Remove…" in its menu.
- **Retry anyway:** a mail with no answer in time is tried again by itself, up to 3 tries; after the 3rd try, or after an unusable answer, it waits for the user's OK and is not tried again by itself. A batch with no answer in time is held at once. "Manual Retry" explains where the earlier attempt went and that one more attempt may be charged again. It names the new provider if the user switched. Only "Retry anyway" sends exactly one more attempt.

### UF-11 — Connect the User's Own Automation (ADR-0002)

**Entry point:** "Automation" in the navigation, **Setup** tab.

**User intent:** Let the user's own job-application automation tell Career Companion about each application it submits.

**Main flow:**

1. User names a token (for example the computer it is used on) and chooses an expiry (30, 90, 180 or 365 days; default 365).
2. NorthList shows the token once, inside a setup prompt (the server address, the token and a pointer to NorthList Apply's connect steps), with "Copy setup prompt", "Copy token only" and a warning that it is not shown again. "Done, I copied it" removes it from the page. The user pastes the prompt into their AI app, which adds NorthList to its own settings and sets the profile line.
3. Under "Set it up by hand instead", the page shows the MCP server URL (the backend's own address, which differs from the page's on the deployed app) and the setup steps: add the server to the AI client's user-level settings with the `Authorization: Bearer` header (never in a repository file), allow the two tools, and add the line `- NorthList server: <address>` to the automation profile (the old `Career Companion server:` line still works). It lists every field that is sent.
4. The list shows each token's name, prefix, status (active, expired, revoked), last use and expiry.

**Edge/error states:**

- **At most 5 active tokens:** creating a sixth is refused with a message; revoke one first.
- **Expiring soon:** in a token's last 14 days the list warns that the automation will stop syncing without an error when it expires.
- **Revoke** asks for confirmation and takes effect at once; the row stays listed.
- **Outcome unknown** (timeout or lost response): the list is refreshed and the user is told to revoke any new token that appears, because its value cannot be shown again. Nothing is resent automatically.

### UF-12 — Automation Reports a Submission (system flow, ADR-0002)

**Trigger:** the user's automation agent appends an `applied` entry to its daily file after the site confirmed the submission, and right then calls `record_application_submission` once with values copied from the entry, including the apply page link, the resume file name and every submitted question and answer. At the end of the session it calls `record_not_submitted_job` for each `skipped` or `needs_user` entry, with the reason. Every send carries `task`: the run's start time and plan (since 2026-11-25).

**Flow:**

1. Career Companion identifies the user from the token only.
2. A repeat of the same `sourceRecordRef` returns `already_recorded`; it only fills fields that are still empty and never changes a saved one.
3. The submission is matched conservatively: no application at that company → a new application is created (`appliedAt` = submission time); exactly one with the same title and none untitled → linked; anything else → waits for review.
4. A linked or created submission adds a "Submitted via automation" timeline entry. The application shows "Applied · via automation" until a user or AI status exists.
5. In the Applications table an automation row also shows the platform, a job link icon (opens the job post in a new tab) and the applied time under the date. The application page gets two tabs: **Overview** (as before) and **Automation details**: job post and apply page links, platform, where the job was found, location, work mode, job ID, submitted time, the site's confirmation, resume file name and all submitted answers. A field that was not sent says "Not sent".
6. The Automation page's **Submitted** tab keeps the review list on top and lists every application the automation sent, archived ones included. **By task (owner, 2026-11-25)**, the default, shows one row per run, newest first, named by its start in the user's time ("Today 10:15 am", "Yesterday 9:02 pm", "Monday 8:40 pm", then "Mon 16 Nov, 9:02 pm"), with "10 of 12 sent", the time taken, each plan item's "8 of 10", a thin bar, and "2 not sent" linking to the Not submitted tab; totals on top (runs, applications sent, time in all, about N min per application). A row opens to its applications in the same table; the newest is open. Applications sent before runs were reported sit in a last group, **Earlier**. **All** keeps the single list. The **Not submitted** tab lists the jobs it did not apply to: company and title, platform with job link, a "Skipped" or "Needs you" tag with the reason, and the time. They never become applications.
7. **Two lists on Applications (owner, 2026-11-10).** The page opens on **In progress**: every application except NorthList Apply ones with no company reply yet, with the status tabs All, Applied, Recruiter contact, Assessment, Interview, Offer, Rejected and Closed. **NorthList Apply** lists every application the automation sent, with a bar ("4 of 12 companies replied") and the tabs All, Replied and Waiting. *Replied* means the application's status (the user's, else the AI's) is set and is not Applied: a "we got your application" mail is not a reply. *Waiting* is no status, or Applied. A replied one shows in both lists, so a NorthList Apply job moves into In progress as soon as the company answers. The counts follow the visibility filter (Active, Archived, All). A row with no status shows "No reply yet". An old link to the "Sent by automation" tab opens NorthList Apply › Waiting.
8. **Portal account (owner, 2026-11-21).** When the application used a Workday or company-portal account, the send carries it, and the **NorthList Apply details** tab shows a **Portal account** box under Submission: sign-in page (link), email, password hidden as dots with **Show** and **Copy**, whether the email was checked, who made the account and when, and how many other applications used it. Show fetches the password and hides it again after 30 seconds or on **Hide**; Copy copies it without showing it. An account the user made themselves shows "You set it yourself. NorthList Apply did not see it." and no buttons. Applications with no portal account show no box.
9. **The name (owner, 2026-11-10).** Wherever a user reads it, the automation is called **NorthList Apply**: the side menu, the page title (still at `/automation`), the application page's **NorthList Apply details** tab, "Sent by NorthList Apply" on the list and in the history, and the product site.

**Never:** resume content, job-site sign-ins (LinkedIn and the like) or any credential other than the portal account's. Unknown fields are rejected (`invalid_input`, naming the field). A failure never blocks applying; the agent retries once, resends failed sends at the end of the session, and a day can be replayed safely. Links open only when they are `http`/`https`; all text is shown as plain text.

### UF-13 — Review an Uncertain Automation Submission (ADR-0002)

**Entry point:** "Waiting for a match" at the top of the Automation page's **Submitted** tab (moved from the old dashboard on 2026-10-11).

**Main flow:** each card shows company, title, platform, destination, location, work mode, submission and recording times, the confirmation text and, for an `http`/`https` URL only, a link to the posting. The user links it to an existing application (choose, then "Link"), creates a new application from it, or ignores it.

**Rules:** the decision is final. Linking sets the application date only if it is empty. If two decisions race, only one applies; the other is told the submission was already resolved. If the outcome is unknown, the list is refreshed and nothing is resent automatically.

---

### UF-14 — See New Job Mail and What It Needs (Mails page)

**Entry point:** the user opens Career Companion. The Mails page is the home page.

**User intent:** see every job mail, what it asks for, and which application it belongs to, without setting anything up first.

**Main flow:**

1. The **Job mails** tab lists one row per conversation (a Gmail thread of job-related mail), newest first (owner, 3 Nov 2026). Under the title the page says how many need the user and how many are past due ("4 mails need you, 2 are past due"); tapping it shows only those.
2. Each row shows the subject, then the next step, then the sender, company, type of mail (Recruiter, Interview, Assessment, Offer, Rejection, Update) and mail count, with coloured initials and a **New** mark until the user opens it.
3. The next step shows what the mail asks for, in the AI's words, with a due date when one is known, and **Past due** in red once it has passed. It works with or without an application. An open step has a blue arrow; a replied one (the user sent a later message the AI has not read yet, or could not read) a reply mark; a done one is grey with a green check and why it closed: "Your reply answered it", "Replaced by a newer mail", "A newer mail confirmed it", "You said you did it" or "Closed with the application".
4. There is no "Mark done" (owner, 24 Oct 2026): an ask closes when the user's reply answers it or a newer mail settles it. An ask done outside mail (a form, a test) has **I did this** in the row's "⋯" menu and the phone swipe. The user can reopen a closed ask, or after a reply ask to be reminded again.
5. On the right the row shows the application and its stage, or **Create application**.

> **Changed 2026-11-18 (owner; approved local mocks `PHONE-LINEAR-mock/`):** a row starts with the person: their picture with the application's status ring on it, the person and the subject, one grey line with the ask and its due date ("Past due" in red once late), then the company with its status ring. On phones the list's big title is "Mails ⌄" (it switches lists), and when mail last came in and what the AI is doing move into the "···" menu, with Refresh. Pulling the list down also refreshes it and asks Gmail for new mail. The Applications list on phones starts with the company and shows each application's next step, with a red "Past due" when it is late.
6. The user can search, filter by action, type and application, show new mail only (all in one Filters menu; on phones Needs action and New only are one tap each), and sort newest first or needs action first. The filters live in the page address, so Back returns to the same view.

> **Changed 2026-11-26 (owner; approved local mock `MISSED-mock/`): Missed.** A request nobody settled leaves Needs action by itself: one day after its deadline, or after 7 days with nothing new in the conversation (also when the last thing is the user's own reply that got no answer). Its row is dim and says **Missed** (on laptops "Missed · Fill the survey · was due Nov 17"); it is counted in no "needs you" number and sends no alert. The line under the title says "1 mail needs you. 2 missed."; "2 missed" and the new **Missed** choice of the Action filter show only those. One action, **Still open** (the row's "⋯" menu, the phone swipe, the mail page and the step's sheet), puts it back in Needs action for 7 days. Requests also close by themselves when their application is Rejected or Closed (also when the AI reads the rejection mail) and when the same ask comes again in a newer mail ("Replaced by a newer mail"); an automatic reply and a "follow up" with no date ask for nothing. On an application, a missed step sits under the open ones, dim and not counted, and the Applications list says "1 missed" in grey. A deadline the app can read shows as a date in the user's own time under Key dates and in "AI read"; one it cannot read keeps the mail's own words. In NorthList Apply's Not submitted list, a job left for the user is "Missed" 7 days after the run.

> **Changed 2026-12-01 (owner decision): Alerts.** On a device with alerts on, a mail that needs the user brings one alert, with or without an application. It is decided once, when the AI first reads the mail, and only for a mail up to 24 hours old. The alert shows the company (else the sender's name) and the step. A tap opens the mail. A follow-up alerts on its day at 9 AM in the app's time zone. When 3 or more conversations need the user at once, one alert says "3 mails need you: …" and opens Needs action. Reading again or linking the mail to an application never alerts. A shown alert closes by itself once its step is done or the mail is opened. When the app opens, it checks whose alerts this device has, and drops another account's, so the next person on a shared computer never sees them. Before 1 Dec an alert came only when a step was made on an application, and a tap opened the application.

**End state:** the user knows what each job mail needs and has acted on it or left it open on purpose.

**Edge/error states:**

- No job mail yet: the page says so and points to Gmail Sync.
- AI access is not ready: a notice on the page says so; mail waits and is listed once it has been read.
- A newer mail replaced the request while the user looked at it: the answer is refused and the row is refreshed.

No label on this page uses an internal pipeline word such as "unmatched" or "processed".

---

### UF-15 — Create an Application from a Mail in One Click

**Entry point:** a conversation with no application shows **Create application**, on the Job mails tab or on the mail's details page.

**Main flow:**

1. The user clicks **Create application**. There is no form: company and role come from what the AI read in the mail.
2. Career Companion creates the application and links every mail of the conversation to it. The timeline, status and actions follow as for any linked mail.
3. Other waiting conversations from the same company join the application by the normal matching rules, so the user is not asked again.

**Variations:**

- The user already has one application that fits: the conversation joins it. No second application is made. Titles fit when they name the same job: extra text in brackets or after a dash, or one title inside the other ("Front-end Developer (only for folks graduated in 2026 or earlier)" fits "Front-end Developer"; 2026-11-17).
- The company has an application, but with another title: the mail page shows **Link to POOLit · Front-end Developer** first and **Create application** second (owner, 2026-11-17). With several, **Link to POOLit** lets the user choose.
- A career contact (a person writing about the user's work, not a job) has no application: the row and the mail page say "No application needed" and offer no button (owner, 2026-11-17).
- More than one application fits: the row offers only those applications to choose from.
- The AI could not read a company name: the row asks for one.
- Pressing twice never creates two applications.

**End state:** the conversation belongs to an application. Later mail from the same company joins it automatically.

---

### UF-16 — Open a Mail and Read the Conversation

**Entry point:** the user opens a row on the Job mails tab or on the **Gmail** tab, or follows **Open mail** from an application's timeline or its Conversations list.

**Main flow:**

1. Career Companion fetches the conversation from Gmail at that moment and shows every message in order: sender, recipients, date, Gmail labels, the text, and attachments with a download link. Under the sender, a mail names the other people it went to ("to me, Daniel Okafor · cc Lena Fischer"). The user's own replies are shown as theirs.
2. For a job mail, a panel beside the conversation shows the next step, what closes it ("Closes by itself when your reply answers it."), **I did this** in its "⋯" for an ask done outside mail, the application or **Create application**, and what the AI read from each mail, labelled as the AI's reading. While the AI reads the user's reply it says so ("GPT-6 Luna · Reading your reply"); a reply that does not answer keeps **Needs action** and says so. A closed step says why and links the mail or reply that closed it. Since 17 Nov 2026: a reply that says no closes the step as "You declined"; a reply that asks them a question shows **Replied**, "Waiting for their reply", until they write again; a reply that says the user no longer wants the job asks "Close the application?" (**Close it**, **Keep open**), and the application closes by itself three days after the reply unless they wrote again.
3. For any other mail opened from the Gmail tab, only the conversation is shown, with a note that Career Companion did not analyze it and keeps nothing from it.
4. **Reply.** Under the conversation the user writes a reply and chooses **Send reply**. It goes to the person who wrote, in the same Gmail conversation, with the earlier mail quoted below (also when that mail came as HTML only; Gmail folds the quote behind "•••"). The box shows who it goes to; no address can be typed. The reply then shows in the conversation, and a job mail's action shows **Replied** at once. **Open in Gmail** and **Reply in Gmail** still lead to Gmail.
   - **Other people on the mail:** when the mail also went to other people, the reply goes to **all of them** unless the user says not. The box says "Reply to all" with the number of people, the person who wrote in **To** and everyone else in **Cc**. The user's own address is left out.
   - **Only the sender:** the link **Reply only to <sender>** sends the reply to that person alone; the box then says who will not get it, and **Reply to all** leads back. These are the only two choices: nobody can be added or removed one by one.
   - **Formatting** (owner, 25 Oct 2026, mock `RICHTEXT-mock.html`): bold, italic, underline, bullet and numbered lists, and links, in the calm look of Linear and Notion. The text sits on the reply card. On a laptop a small bar floats over selected words; quiet format icons sit beside **Send reply** for people who do not select first, and each names its shortcut (⌘B, ⌘I, ⌘U, ⌘K). Typing `**word**`, `_word_`, "- " or "1. " formats as you go, and pasted Markdown turns into formatting. ⌘K turns the floating bar into one link field: paste, then Enter; on a link, a small card offers edit, remove and open. Text pasted from Word or a web page keeps only these formats. On a phone there is no floating bar: the format row sits above the keyboard, and **Send** sits in the reply screen's top bar, grey until there is text (owner, 15 Nov 2026).
   - **Unsent text** stays in this browser only, so a reload does not lose it. The closed reply bar then says "Draft" with the first words (on a phone the floating button says **Open draft**), and the open box says "Not sent yet. Kept on this device only." with **Discard** (and an Undo). Sending, discarding or signing out removes it.
   - **AI help inside the reply** (owner, 24 Oct 2026; one way in since 1 Dec 2026, mock `REPLY-MERGE-mock/`): there is one Reply, no separate AI button. While the reply is empty, up to three reply choices for a mail that expects an answer ("Send my free times") and a line **Tell AI what to say…** ("I'm free Tue after 3") sit under the text; its arrow or Enter writes. They go away once the user types. Once the reply has text, **Improve** offers Improve writing, Make it shorter and Make it more formal: the AI rewrites the user's own words and keeps every fact. One AI call per click; the box is locked while it works, and **Stop** lets the user type instead. The text goes into the box with its formatting and the note "Written by GPT-6 Luna from the whole conversation. Check it before you send." (or "Improved by GPT-6 Luna. …") with **Undo**, until the user changes the text. Nothing is sent by itself. When the AI is busy or the daily limit is reached, one line says so; with no AI set up, one line says where to choose it and there is no Improve. On a phone the choices sit side by side in one row to swipe and step aside while the line is in use, and Improve ends the tool bar above the keyboard.
   - **Files** (owner, 11 Dec 2026): the paperclip beside Improve (on a phone, in the tool bar above the keyboard) attaches files: PDF, Word, text and picture files, up to 5 and 10 MB together. When the user has sent documents before, it opens a menu: **From this computer** (**From this phone**) and **Sent before**, the newest documents from their Gmail Sent folder, one click each; with none, it opens the file picker at once. On a phone the picker also shows Google Drive. The files show as chips under the text with their size and a remove button; a file sent before opens (PDF or picture) or downloads from its chip. A file that cannot go says why at once ("You can attach up to 5 files."). When the text says a file is attached and none is, the note under the reply says "Your reply mentions a file, but none is attached." It does not block Send. Write with AI knows the names of the files, so the draft says "attached" only when a file is. After the reply is sent the files are gone from the box; nothing is kept. In the conversation, the user's own PDFs and pictures open in a new tab; a file from someone else downloads.
5. Opening a conversation ends its New mark.

**Reply edge states:**

- **Gmail was connected before replying existed:** the box shows **Allow sending**. Google asks once for the permission to send, and the user comes back to the same mail. Nothing the app holds is lost.
- **Gmail does not answer:** the box says "Could not confirm that your reply was sent" and keeps the text. Nothing is sent again by itself: the user checks the conversation, then chooses **Send again** or not.
- **Nobody else wrote in the conversation:** there is no reply box. The app never writes to an address the user did not hear from.
- **Not in this version:** new mail, attachments, adding or removing single receivers, saved drafts and formatting.

**The Gmail tab** lists the inbox live from Gmail, newest first, with Older and Newer. It has no filters, no search and no actions on the list. A mail is answered from its details page. Rows that are job mail are marked and open with the job panel.

**Privacy:** the mail text is fetched on open, shown and dropped. It is never stored or logged. A sender's HTML cannot run scripts, and pictures from the internet stay blocked until the user asks for them. The text of a reply goes to Gmail and is not stored or logged by Career Companion either.

**Edge/error states:**

- Gmail is not connected, or access ended: the page says so and links to Gmail Sync. The job panel still shows.
- The mail is no longer in Gmail, or Gmail cannot be reached: the page says so and offers to try again.
- A reply sent in Gmail shows in the conversation at once, and as **Replied** on the action as soon as the mail is opened in the app (since 14 Dec 2026), or after the next sync.

---

### UF-17 — Set a Password and Sign In with It

**Entry point:** A signed-in user opens the **Account** page.

**User intent:** Sign in with email and password as well as with Google.

**Main flow:**

1. The Account page shows the user's email and how they sign in: Google, and whether a password is set.
2. User enters a new password twice (at least 10 characters) and saves it.
3. From then on the login page accepts the email and that password.
4. To change the password, the user also enters the current one. After a change, the user is signed out everywhere else.

**Forgot password:** Career Companion sends no email. The user signs in with Google and sets a new password on the Account page.

**Rules:**

- A new account is created by Google sign-in only. There is no sign-up with a password.
- Career Companion never shows, logs or returns a password.

### UF-18 — The Owner Checks Accounts on the Admin Page (18 Nov 2026)

**Entry point:** The owner, signed in with an email in `ADMIN_EMAILS`, opens **Admin** (laptop menu, group "Owner"; phone Settings tab, Owner › Admin).

**User intent:** See how full the beta is, who uses the app and what is broken, and suspend or resume an account.

**Four tabs** (owner, 2026-12-18; approved local mock `MOCKS/admin-1218/`): the page has **Overview**, **Accounts**, **Lists** and **Messages**, on laptops as underlined words and on phones as a switch under the title. Overview opens first and carries the number of things that need a look. The open tab, the account filter and the open account are in the address (`/admin?tab=accounts&filter=look&account=<id>`), so Back and a reload keep the place.

- **Overview:** Needs a look, the beta's four numbers, AI calls per day, the five newest accounts, and at the side the Free AI panel (state, waiting mails, money, Try free AI now, Turn off) and a shortcut to Messages. A row about accounts has **Show accounts**, which opens the Accounts tab with only those that need a look.
- **Accounts:** search by name or email, and the filters All, Needs a look, Suspended and Test, each with its count. A row opens the account at the side (laptops) or on its own page (phones): its state in one line, every fact, **Read waiting mails now**, **Message** and **Suspend…** or **Resume**. The table has no buttons of its own.
- **Lists:** the core list (step 9) and Release invites (step 8).
- **Messages:** write a message with a preview of how users will see it, and the last 10 sent (step 7).

**Main flow:**

1. The top of Overview shows the real accounts against the beta limit, Gmail connected, new this week and AI calls today.
2. "Needs a look" lists only what needs the owner now: resume requests (with their text and a Resume button), paused free AI models, free AI money running low, failing Gmail syncs, mails the AI could not read, own-key problems and daily limits reached. With none, it says "All good".
3. "Accounts" lists every account, newest first, 25 at a time, with sign-up, last active, Gmail, AI, mails checked in 30 days and applications. Test accounts have a grey tag and do not count toward the beta.
4. "AI use" shows AI calls per day for 14 days and the free AI money: spent today and this month, and left under the key's credit limit.
5. **Suspend:** the owner opens an account, presses **Suspend…**, writes why (required; the user sees it) and confirms. The row shows "Suspended"; the open account has a Resume button.
6. **Resume:** the owner presses Resume on the open account or on the resume request. Everything starts again as before.
7. **Messages:** the owner writes a short message to everyone or one account, optionally also as a push alert, and presses Send. The last 10 sent are listed, each with Remove (UF-20).
8. **Release invites** (22 Nov 2026): on the Lists tab, everyone who asked for an invite while the beta was full (UF-21): email, where they heard about NorthList, date; newest first, 10 then Show all. **Copy emails** copies every email, one per line, for the release mail. On phones the same rows are on the Lists tab, with Copy emails at the top.
9. **Core list** (18 Dec 2026): on the Lists tab, above Release invites, everyone who pressed "Join the core list" in the steps before Google's Gmail screen: email, name, the day they joined; newest first, 10 then Show all. **Copy emails** copies every email, one per line. The owner writes to them himself; the app sends them nothing. On phones the same rows are on the Lists tab, above Release invites, with Copy emails at the top.

**On phones** (owner, 2026-11-18; approved local mock `PHONE-LINEAR-mock/`, screens 13 to 15): the Overview tab shows the four numbers in one line, then Needs a look, the free AI with its money and AI calls per day, all as plain rows. Accounts, Lists and Messages are their own tabs (2026-12-18).

- **An account** opens its own page (`/admin/accounts/<id>`): the name, a grey line with sign-up and last active, and its facts as pills (Gmail, AI, limits, mails, applications). Under them are rows: **Message this account**, and **Suspend…** in red, which opens a sheet where the reason is required; a suspended account has Resume instead.
- **Free AI money** (today, this month, what is left) and AI calls per day are on the Overview tab. The old address `/admin/money` opens the Admin page.
- **Message to everyone** sits in the bottom bar of the Messages tab only and opens **Write a message**, a tall sheet: To as a pill (everyone or one account), the text, the alert switch (off) and Send. The last sent messages, each with Remove, are on the tab behind it.

**Rules:**

- Anyone not in `ADMIN_EMAILS` sees "Page not found" at `/admin`; the server answers 404.
- The page never shows a mail's text, subject or sender.
- The owner cannot suspend their own account.

### UF-19 — A Suspended User Asks to Be Resumed (18 Nov 2026)

**Entry point:** A user whose account the owner suspended signs in.

**Main flow:**

1. Sign-in works, but instead of the app the user sees "Your account is suspended", the owner's reason ("Why: …"), that their data is kept and that Gmail is not read while suspended, and Sign out.
2. The user writes to the owner in "Ask to resume" (up to 1,000 characters) and presses Send. The page then says when the request was sent; the user can change it.
3. When the owner resumes the account, the app opens as before on the next load. The next Gmail sync reads the mail that came in meanwhile, up to 30 days back.

**Rules:**

- While suspended: no Gmail sync, no NorthList Apply, no alerts. Nothing is deleted.
- Suspended in the middle of using the app, the app reloads into the suspended page.
- A reply to a request comes by the owner's own email; the app sends none.

### UF-20 — A User Reads a Message from NorthList (18 Nov 2026)

**Entry point:** The owner sent a message to everyone, or to this user, from the Admin page (UF-18).

**Main flow:**

1. At the top of every app page, laptop and phone, the user sees "Message from NorthList", when it was sent, and the text.
2. The user closes it (×). It stays closed on all their devices.
3. If the owner also sent it as an alert, the user's devices with alerts on show it as a push alert ("NorthList" and the text); a tap opens the app.

**Rules:**

- A message to everyone reaches the accounts that existed when it was sent.
- Plain text only. A message the owner removed is no longer shown.
- A suspended user sees only the suspended page, not messages.

### UF-21 — Someone Asks for an Invite While the Beta Is Full (22 Nov 2026)

**Entry point:** A new person continues with Google while the beta has all its places, and lands on the sign-in page with "The NorthList beta is full."

**Main flow:**

1. Under the warning: "Leave your email and we'll send you an invite when NorthList opens to everyone." On phones, **Get an invite** opens the form in a sheet.
2. The person enters an email and taps where they heard about NorthList (Other opens a small "Where?" field), then presses **Get an invite**.
3. The form turns into "You're on the list.", with the email the invite will go to.
4. The owner sees the request on the Admin page (UF-18 step 8).

**Rules:**

- No account is made. Only the email, the answer and the date are kept (privacy policy, "What NorthList keeps").
- The same email again shows the same thank-you and keeps the first request.
- Members still sign in under the form ("Already have an account? Sign in").
- The app sends no mail; the owner writes to the list at the release.

---

## 4. Cross-Flow State Rules

### 4.1 Authentication state

A user must be authenticated before accessing their Career Companion job-search data. A suspended user is signed in but reaches only the suspended page (UF-19).

### 4.2 Gmail connection state

The product must distinguish at least:

- Not connected
- Connected
- Syncing
- Sync completed
- Sync failed/partially failed
- Authorization revoked/expired

### 4.3 Processing state

Email processing should be treated as asynchronous work. A message may be:

- Pending
- Processing
- Processed
- Ignored as non-relevant
- Failed

### 4.4 Application status provenance

Application status may be informed by email-derived evidence or explicit user correction. The system must preserve enough provenance to distinguish automated inference from user-confirmed state.

Detailed status transition and conflict-resolution rules are intentionally deferred to the application/domain design phase.

### 4.5 Action lifecycle

An actionable item should have an explicit lifecycle sufficient to distinguish at least:

- Open/pending
- Completed
- Dismissed/ignored
- Obsolete when later job-search events invalidate it

The exact domain model will be defined during data design.

### 4.6 Privacy and data handling

Career Companion should minimize persisted Gmail content and prefer structured job-search information and necessary metadata over permanently storing complete email bodies when possible. Temporary processing data should be distinguishable from persisted application data, and access must remain scoped to the authenticated user.

Since 2026-10-11 the user can read a mail's text in the app (UF-16). The text is fetched from Gmail when the mail is opened and is never stored or logged. Of the user's own sent mail, only the message ID, thread ID and sent time are kept, to show that they replied. Since 2026-10-13 the user can also reply from the app; that text is handed to Gmail and kept nowhere else. Since 2026-10-25, when a conversation still needs something, the new text of the user's reply goes to their AI once to see what it answers, and "Write with AI" sends the whole conversation, any choice or hint, and the user's first name when the user clicks; neither text nor draft is kept.

Since 2026-10-26 the app keeps almost nothing of mail that is not about a job: only Gmail's IDs, the date and that it is not a job mail, deleted after 35 days, and no Not job mails list. The user can delete a conversation or an application from its "…" menu, and block a company's new mail (Mails › Restricted lists the blocks). Gmail itself is never changed.

Since 2026-11-01 deleting an application also deletes what the user's automation reported for it (links, answers, resume file name, confirmation). Jobs the automation did not apply to, and submissions ignored in "Waiting for a match", have no delete and stay until the account is deleted. A revoked token stays listed with its name and dates.

Since 2026-12-18 the user can delete the account in the app: Account › Delete account (the last section; on phones the last row). A dialog says what is deleted and that it cannot be undone, and asks for the account's email. On Delete account, the account and all its data are deleted at once, NorthList asks Google to cancel its Gmail access, and every device is signed out; the sign-in page then says "Your account and all its data are deleted." Gmail itself is never changed. Writing to the owner stays for people who cannot sign in, and for suspended accounts.

### 4.7 External service failure isolation

Failure of Gmail or the AI provider should not unnecessarily destroy already persisted Career Companion data. A downstream notification integration is not part of the MVP user flows.

---

## 5. Important Product Boundaries

These flows intentionally do **not** include:

- Applying to jobs automatically (Career Companion only receives submissions reported by the user's own automation, UF-12)
- Job discovery/job-board aggregation
- Resume generation or optimization
- Interview coaching
- Outlook/LinkedIn/Slack/WhatsApp/Telegram integrations
- Advanced analytics
- Complex search/filter functionality
- Full email-client functionality
- Enterprise/team workflows
- Discord notifications in the MVP *(2026-10-15: Discord notifications exist for one configured user only, `DISCORD_USER_ID`; it is the owner's own tool, not a product feature)*

These are outside the MVP boundary established by Product Vision and MVP Scope.

---

## 6. End-to-End MVP Journey

The primary MVP journey is:

**Sign in → First-run onboarding → Connect Gmail → Initial sync → Ongoing email sync → AI processing → Mails page: see what each job mail needs → Create the application in one click (or it links by itself) → Open the mail and reply in Gmail → Review application/actions → Manually correct status when necessary**

The key product outcome is not successful email synchronization by itself. The successful outcome is that the user can understand their job-search state and know what requires attention without manually organizing Gmail.

---

## 7. Review Status

COM-4 review incorporated the following decisions:

- Discord notification flow removed from MVP.
- First-run/onboarding flow added.
- Ongoing email sync flow added.
- Manual application status correction flow added.
- Application detail/timeline retained as a core MVP behavior with a controlled boundary.
- Application matching ambiguity explicitly acknowledged and deferred for detailed domain design.
- Detailed status transition/conflict rules deferred to domain design.
- Action lifecycle clarified at behavioral level.
- Privacy/data minimization expectations made explicit.
- Search/filter references removed from the application-detail entry point.

The document is now considered sufficient as the behavioral foundation for the next design phase.

## Document Versioning

| Version | Date | Notes |
|---------|------|-------|
| 0.1 | 2026-08-30 | Initial COM-4 user-flow definition. |
| 1.0 | 2026-08-30 | Incorporated review findings; finalized MVP flows and boundaries. |
| 1.1 | 2026-10-02 | Added UF-11 to UF-13: automation tokens, automation-reported submissions and their review (ADR-0002). |
| 1.2 | 2026-10-11 | Mail-first walkthrough (COM-158): added UF-14 to UF-16; the Mails page replaces the dashboard as home; the automation review moved to the Automation page. |
| 1.3 | 2026-10-21 | Full automation details (COM-277): UF-11 to UF-13 updated for the Automation page tabs, the application page's Automation details tab, the table's automation cells and the jobs not submitted. |
| 1.3 | 2026-10-12 | Sign-in with email and password (COM-183): UF-01 renamed "Sign In"; added UF-17. Dev mode and its mail sandbox are a testing tool, described in engineering/dev-mode.md, not a user flow. |
| 1.4 | 2026-10-13 | UF-16: reply to a mail from the app (COM-176); a reply goes to everyone on the mail unless the user chooses the sender alone, and a mail names the other people on it. UF-03 names the send permission. The Agenda is back in the navigation as "Coming soon". |
| 1.5 | 2026-10-15 | Dated notes where the app differs: no first-run screen (UF-02); connecting does not start a sync (UF-03); sync runs on Sync Now and twice a day (UF-04); mail never creates an application by itself (UF-05); Discord for one configured user (§5). |
| 1.6 | 2026-10-24 | UF-10: the free AI (owner decision): a new user goes to the AI providers page after connecting Gmail, the confirm dialog, its shared pauses, and "Use Career Companion free AI instead". UF-04: sync every hour. |
| 1.7 | 2026-10-24 | UF-10: the free AI as a backup next to the user's own key (owner decision): "Add as backup", and "Use Career Companion free AI instead" then opens "Make active". |
| 1.8 | 2026-10-24 | UF-04: the AI reading status in the side menu and the phone top bar (owner decision). |
| 1.9 | 2026-10-27 | UF-06: the Dashboard is built and is the home page, first in the menu (owner decision); its numbers and rules are in dashboard.md. |
| 2.0 | 2026-11-01 | §4.6: deleting an application also deletes what the automation reported for it; jobs not applied to and ignored submissions stay until the account is deleted (owner decision). |
| 2.1 | 2026-11-02 | UF-11: the automation is NorthList Apply, and its profile line is `- NorthList server: <address>`; the old `Career Companion server:` line still works (owner decision). |
| 2.3 | 2026-11-03 | UF-01: Continue with Google first on the new sign-in page; UF-14: the Mails list is newest first, with the "need you" line, the next step on each row and one Filters menu (owner decisions, COM-433). |
| 2.4 | 2026-11-10 | UF-12: the Applications page has two lists, In progress and NorthList Apply, with the reply rule; "Automation" is called NorthList Apply wherever a user reads it (owner decision). |
| 2.5 | 2026-11-15 | UF-03 and UF-10: the first run (owner decision): Connect Gmail turns on the free AI for a user with no AI (the line under the button and "What is sent" are the agreement), starts the first sync at once (7 days back) and returns to the Dashboard; without the free AI, the AI providers page as before. |
| 2.2 | 2026-11-03 | UF-11: the setup prompt: the token is shown once inside a prompt the user pastes into their AI app, which connects itself; 365 days by default; the manual steps stay under "Set it up by hand instead" (owner decision). |
| 2.5 | 2026-11-15 | UF-01: on phones Continue with Google is the one main button and email sign-in opens in a sheet from "Sign in with email" (owner decision, approved mock `SIGNIN-PHONE-mock/`). |
| 2.6 | 2026-11-17 | UF-03: the Gmail sync page is a summary: what the app has read in 30 days and how mail is read; every mail it read has its own page (owner decision, approved mock `GMAIL-SUMMARY-mock/`). |
| 2.7 | 2026-11-18 | Added UF-18 (the owner's Admin page: accounts, what needs a look, AI use and money, Suspend and Resume) and UF-19 (a suspended user asks to be resumed); §4.1 notes the suspended page (owner decision, approved mock `ADMIN-PANEL-mock/`). |
| 2.8 | 2026-11-18 | UF-18 step 7 and UF-20: messages from the Admin page to everyone or one account, shown until closed, with an optional push alert (owner decision, approved mock `OWNER-MESSAGES-mock/`). |
| 2.9 | 2026-11-19 | The Linear iOS look (owner decision, approved mocks `PHONE-LINEAR-mock/`): UF-06 Today and the Charts and rates page on phones; UF-09 the status pill and Status sheet on a phone's mail and application pages; UF-14 person-first mail rows and the next step on phone application rows; UF-18 the phone's account page, Free AI money page and Write a message sheet. |
| 3.0 | 2026-11-21 | UF-06: phone Today shows its charts on the page; the Charts and rates page is gone (owner decision). |
| 3.1 | 2026-11-22 | UF-02: the guided first run is built (owner decision, approved mock `POSTS-SPACES-mock/northlist.html`): Welcome, Connect Gmail, Install, Alerts, Theme, How it works, Your AI, Done; resumes where the user stopped; existing accounts never see it. It replaces the 15 Nov "no tour" choice. |
| 3.2 | 2026-11-22 | UF-18 step 8 and UF-21: "Get an invite" on the sign-in page while the beta is full, and the Release invites list on the Admin page (owner decision, approved mock `INVITE-mock/`). |
| 3.3 | 2026-12-01 | UF-02 steps 3 and 4 and UF-14: alerts per mail (owner decision): one alert per mail that needs the user, from the AI's first read, for mails up to 24 hours old; a tap opens the mail; 3 or more at once come as one "N mails need you" alert; a follow-up alerts on its day at 9 AM; shown alerts close once done; the app drops another account's device when it opens; new iPhone Home Screen words. |
| 3.4 | 2026-12-18 | §4.6: the user can delete the account and all its data in the app, on the Account page (owner decision). |
