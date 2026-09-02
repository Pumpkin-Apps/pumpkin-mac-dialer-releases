# Pumpkin Mac Dialer

**A cold-call console for macOS that dials through your own iPhone.** Import a Google Maps lead scrape, work the list, and log every dial — with your real caller ID on every call, and your data in a SQLite file on your own disk.

### [⬇︎ Download the latest release](../../releases/latest)

macOS 11+ · Universal (Apple Silicon + Intel) · signed and notarized by Apple · free

---

## Contents

- [The problems it solves](#the-problems-it-solves)
- [Who it's for](#who-its-for)
- [How it works, in one picture](#how-it-works-in-one-picture)
- [Installing](#installing)
- [The eight sections](#the-eight-sections)
- **Then, in detail:** [Importing](#importing-a-scrape) · [Working the list](#working-the-list) · [Making a call](#making-a-call) · [Dispositions](#dispositions) · [Timezones](#timezones-and-calling-windows) · [Number validation](#validating-phone-numbers) · [Texting](#texting) · [Reminders](#appointment-reminders) · [Activity](#activity--what-they-did) · [Outbound / CRM](#outbound--the-gohighlevel-work-queue) · [Stats](#stats) · [Follow-ups](#follow-ups-and-todoist)
- [Mac app specifics](#what-the-mac-app-adds) · [Permissions](#permissions) · [Your data](#where-your-data-lives) · [Backups](#backups) · [Privacy](#privacy)

---

## The problems it solves

### 1. The spreadsheet loses your place

This is the one that started it. When you track calls **in the scrape itself**, your progress is a *row position* — and the moment you sort by rating, or filter to one city, or the scraper hands you a refreshed export, that position is meaningless. You lose where you were, or you call people twice, or you skip them entirely.

Here, call state lives on the **business**, keyed by its Google Place ID. Never on a row. Sort, filter, search, shuffle, re-import a fresh scrape of the same area — the queue is always *"the next lead in this view I haven't dispositioned today."* Nothing you do to the view can lose your place.

### 2. Dialers give you a phone number nobody answers

A VoIP dialer is a monthly bill that hands you an unfamiliar number. Local businesses screen unknown numbers, and when someone *does* call back they reach a system, not you.

This dials over **your own iPhone's cellular line** through FaceTime Continuity. Same number you'd call from anyway, so callbacks ring your actual phone. No dialer subscription, no second number, no porting.

### 3. Your CRM has no idea what your phone did

A CRM knows what you *typed into it*. It cannot know that the number you rang on Tuesday rang you back on Thursday, or that a prospect texted you and it's sitting unread.

This reads your Mac's Messages and call-history databases — **read-only, nothing written back** — and matches every text and call to a lead by number. So "did they ring back?" and "has anyone on my list texted me?" become a page you look at instead of a thing you hope you noticed.

It's also the antidote to self-reported stats: the app shows what the **phone** did next to what you **logged**, and tells you how many it couldn't match. "23 dialled without a disposition" is visible rather than deduced.

### 4. Leads fall out of the pipeline silently

The classic hole: you get a No Answer, you don't fill in the follow-up box, and that lead is never surfaced again. Nothing failed, nothing alerted, it just quietly stopped existing.

The outbound queue computes a next-touch date for **every** call, from your input if you gave one and from a cadence table if you didn't. A lead is `owed`, `waiting`, or `exited` — and if it exited, it records *why*.

### 5. Calling people at 6am

Scrapes span time zones and don't tell you which. This detects a lead's timezone offline from ZIP, area code, city and state — no API, no cost — shows their local time next to the phone number in red when it's outside your calling window, and gives you a **Callable now** filter so the queue only contains people it's reasonable to ring.

### 6. Automated reminders that read like a robot

A meeting reminder from a CRM shortcode, quoting a time in the wrong timezone, is worse than no reminder. This sends appointment reminders **from your own iPhone number, in the existing thread**, worded in the recipient's local time — and if it doesn't know their timezone, it *holds the message* rather than sending a confidently wrong time.

### 7. Your data living on someone else's computer

Everything is one SQLite file on your disk. No account, no cloud, no telemetry. If this project vanished tomorrow the file would still open in any SQLite browser.

---

## Who it's for

**A good fit if you:**

- Cold-call **local businesses** from scraped lists (Google Maps exports and similar `.xlsx`/`.csv`)
- Work on a **Mac with an iPhone** on the same Apple account
- Want your **own number** on the caller ID, not a dialer's
- Are one person or a small team where **each person runs their own copy**
- Care about honest numbers — connect rate, conversation rate, close rate on people you actually spoke to
- Optionally run **GoHighLevel** and want a call console that keeps it in sync

**Not a fit if you:**

- Need a **power dialer or auto-dialer** — this dials one number at a time, deliberately
- Need a **shared team queue** on a server — every install is independent, with its own database
- Are on **Windows or Linux** — it's macOS-only, and structurally so (it drives FaceTime and Messages)
- Need a **predictive dialer, call recording, or IVR**
- Want a hosted CRM — this is a console that works *with* your phone and your CRM, not a replacement for either

**You do not need:** a GoHighLevel account, a Todoist account, or a PhoneValidator key. All three are optional integrations; the app is fully usable with none of them.

---

## How it works, in one picture

```
   Google Maps scrape (.xlsx / .csv)
              │  import, fuzzy column matching, dedupe on Place ID
              ▼
   ┌───────────────────────────────┐
   │   SQLite on your disk         │ ◀── the only source of truth for your work
   │   ~/Library/Application       │
   │   Support/Pumpkin Mac Dialer  │
   └───────────────────────────────┘
       │            ▲            │
       │            │            └──▶ GoHighLevel  (optional, two-way)
       │            │            └──▶ Todoist      (optional, follow-ups)
       │            │
       │            └── read-only ── Messages + call history on your Mac
       │                             ("did they ring back? did they text?")
       ▼
   AppleScript ──▶ FaceTime  (dials over your iPhone's cellular line)
               ──▶ Messages  (texts from your own number)
               ──▶ Chrome    (opens the Google profile in your signed-in browser)
```

The app is a local web server running inside a Mac app. Nothing is uploaded anywhere. The only outbound network calls are the optional integrations you configure, plus a check for app updates.

---

## Installing

1. [Download the `.dmg`](../../releases/latest)
2. Open it and drag **Pumpkin Mac Dialer** to Applications
3. Launch it

It's signed with an Apple Developer ID and notarized, so it opens with no security warning and no right-click-Open dance.

**Requirements:** macOS 11 (Big Sur) or later. Placing calls needs an iPhone signed into the same Apple account with **Wi-Fi Calling** / "Calls from iPhone" enabled — that's what lets the Mac dial over the phone's cellular line.

**Updates** download in the background and install on next launch. Turn it off in *Settings → This Mac*.

---

## The eight sections

| Section | What it's for |
|---|---|
| **Call Console** | The main event. Your lead table, filters, and the call panel |
| **Outbound** | The GoHighLevel work queue — what you owe a touch on, and what's overdue |
| **Activity** | What *they* did: inbound texts and callbacks from people on your lists |
| **Reminders** | Booked meetings, the reminder rules, and the send queue |
| **Follow-ups** | Tasks you set during calls, with reschedule and complete |
| **Stats** | Performance — what you logged, and separately what the phone actually did |
| **Import** | Upload a scrape, preview the column mapping, manage campaigns |
| **Settings** | Seven tabs: Calling, Dispositions, Follow-up, Reminders, Phone numbers, GoHighLevel, This Mac |

---

# In detail

## Importing a scrape

Drop in an `.xlsx` or `.csv`. Column names are matched **fuzzily**, so exports with different layouts all work — `Business Name`, `Name` and `Company` all land in the same field, as do `Phone_1`, `Phone Number` and `Clean phone`. A preview shows exactly what matched and what was ignored **before anything is written**.

**Deduplication** is on Google Place ID, falling back to phone, then name+city. This is what makes re-importing safe: pull a refreshed scrape of the same area and it updates the business details while keeping every call you've already logged. A business appearing in two scrapes is *one* lead tagged with both campaigns — you never call it twice by accident.

If your export has a `Call Disposition` column already, those are carried across as historical calls, flagged `imported` and excluded from performance stats since their dates aren't known.

## Working the list

**Filters** — campaign, status, disposition, state, timezone, has-email, rating, validation status, and free-text search.

**Rows per page** — 25 to 1000. Page with first/previous/next/last or type a page number. Narrowing a filter while deep in the list drops you on the last real page rather than a blank one.

**Sort** — click any column header; clicking the active one flips direction. Columns showing two things cycle through both: **Phone** goes number → line type → carrier, **Business** goes name → category → city, **Rating** goes rating → review count.

**Shuffle** — deals the filtered list into a random order that stays fixed while you work it, so paging shows every lead exactly once. Useful for not calling the same alphabetical head of the list every morning, and for sampling a big scrape without bias toward wherever the scraper started.

Your filters, sort, search and page size **persist across quits**, stored in the database rather than the browser — the packaged app runs on a different local port each launch, so browser storage alone silently reset every time.

Sorting and paging never touch call state, so **Save & next** keeps working across a page break and re-sorting mid-session doesn't lose your place.

## Making a call

1. Click a lead, or hit **Start calling** to take them in order.
2. The Google Business Profile opens in a **new tab of the Chrome window you're already in** — your real profile, already signed in. The website, if there is one, opens in its own window so it doesn't bury the profile.
3. Dial. The Call button places it through your iPhone.
4. Pick a disposition — `1`–`0` are shortcuts for the ones you've enabled.
5. Type notes; set a next action and due date if there is one.
6. **Save & next** (`⌘↵`) logs the call, writes the follow-up, pushes it to Todoist, and moves on.

| Key | Action |
|-----|--------|
| `1`–`0` | Pick a common disposition |
| `G` | Open the Google profile |
| `W` | Open the website |
| `⌘↵` | Save and go to the next lead |
| `⌘S` | Save and stay |
| `Esc` | Close the panel |

**Dialling method** (*Settings → Calling*) matters more than it looks. **iPhone** (the default) opens `tel://`, asking FaceTime to dial over your iPhone's carrier line — it reaches any number, and it's what cold calling needs. **FaceTime Audio** is an Apple-to-Apple internet call that only connects if the person has an Apple device signed into FaceTime with that number; on a scraped business list it will usually just fail. It's there for calling back someone who reached you that way.

**When your phone rings**, a card appears in the corner with who's calling — the name, the business, where they are, and what happened last time you spoke — before you pick up. Caller ID gives you a number; in the middle of a call day that's the least useful thing it could give you. The menu bar icon also turns green while you're on a call, for when the window is closed.

## Dispositions

About thirty outcomes, each declaring what it counts as, which is what makes the stats work with no extra bookkeeping:

- **No contact** — no answer, voicemail, busy, IVR, bad/wrong number, closed
- **Gatekeeper** — blocked, callback time given, decision-maker unavailable, email only
- **Conversation** — the full range from *Not interested (no budget)* through *Requested proposal*, *Appointment booked*, and *Sale*
- **Admin** — skipped, research needed, duplicate (these don't count as dials)

Thirty is the right level of detail for a stats page and far too much to read during a live call, so ***Settings → Dispositions*** picks the subset the call panels actually offer. **Eight are on out of the box**, chosen to cover every stats bucket exactly once — two flavours of no-contact, a dead number, a rejection, a callback, a warm one, a win — plus the opt-out, which is a compliance record rather than a preference.

Two consequences worth knowing:

- **Number keys follow the list.** Shortcuts are assigned by position, so they always run `1, 2, 3` with no gaps however many you switch off. Change the list and the keys move.
- **Nothing is retroactive.** Switching one off stops it being *offered*. Every call already logged against it still counts and still shows its badge.

## Timezones and calling windows

Detection is **offline, free and instant** — a lookup table, no API and no rate limit, so backfilling every lead in the database is one transaction. Sources are tried in descending order of trustworthiness and the winner is **recorded**, so you can see *why* the app thinks someone is in Denver:

| Order | Source | Confidence |
|---|---|---|
| 1 | Timezone from your CRM | high — it resolved this already, don't second-guess it |
| 2 | ZIP prefix | high — geography doesn't move |
| 3 | Area code | medium — nearly every lead has a phone, but numbers move with people |
| 4 | City (for split states) | medium |
| 5 | State | low where the state is split, high otherwise |

Split states (Florida, Indiana, Kansas, Kentucky, Michigan, Nebraska, the Dakotas, Oregon, Tennessee, Texas, Idaho) are resolved by ZIP or area code. Area codes that genuinely straddle a boundary resolve to their majority zone and are flagged **low confidence** — the UI then shows `≈ 6:47 AM PDT (guessed from area code)` so an uncertain guess never looks authoritative. Toll-free and non-geographic numbers return *nothing* rather than a wrong guess. You can override any lead's zone by hand, and a manual override is never overwritten by re-detection.

Zones are stored as IANA ids (`America/Los_Angeles`), not UTC offsets, so daylight saving is handled by the system's timezone data — an offset stored in March is wrong in November.

**What you do with it:**

- **`Callable now`** filter — the queue contains only zones currently inside your window
- **Timezone dropdown** — work a block deliberately (east coast first thing, west coast after lunch)
- **`Hide unknown`** — leads whose zone couldn't be determined, so you decide whether to risk them
- **Sort by local time** — work east-to-west as the day moves
- A **`Local`** column (`2:14p PDT`, green inside the window, amber near an edge, red outside) and the lead's local time beside the big phone number in the call panel, in red when it's outside the window — because that's the moment the mistake gets made

The window is a setting, defaulting to **09:00–20:00, Mon–Fri**. Twenty hundred rather than twenty-one because most people consider 8pm the polite ceiling; the FCC's telemarketing rule is 8am–9pm local, so the default sits inside it on both ends.

## Validating phone numbers

Scrapes lie about phone numbers — the `Phone Type` column is often blank, often stale, sometimes just wrong. **Validate numbers** runs everything matching your current filters through [PhoneValidator](https://www.phonevalidator.com) and fills in the real line type, carrier, location and a fake-number verdict.

Lookups cost money (about $0.004 each), so the run is **gated five ways and shows you the arithmetic before it spends anything**:

| Gate | Effect |
|---|---|
| No phone number | Nothing to look up |
| Already validated | Skipped — a lead is validated **once**, permanently |
| Line type came with the import | Skipped — a scrape that already says "Cell Phone" was validated before it got here. A blank or `Unknown` is the *absence* of an answer, so those still get looked up |
| Answer already on file | Applied free — the cache is keyed by *number*, so the same business in three scrapes costs one credit |
| Duplicate within the run | One lookup, fanned out to every lead holding that number |

What survives all five is the only thing charged, and you confirm the count and cost before it starts. Transient failures leave the lead unvalidated so the next run retries. Account-level failures — bad key, out of funds — **stop the whole run immediately** rather than firing the rest of your list at a dead account.

Fake numbers get marked **Bad number**, which takes them out of the queue; won, booked and DNC leads are never overwritten. Re-checking is opt-in and always priced.

*This is entirely optional — without a key, everything else works.*

## Texting

Choosing **Text them** renders your template, lets you edit it, and opens **Messages** with recipient and body pre-filled. It opens a **draft** — nothing sends until you hit return. The body also goes to your clipboard, because macOS versions vary in whether they honour a prefilled body.

Placeholders: `{first_name}` `{business_name}` `{city}` `{category}` `{rating}` `{reviews}` `{my_name}` `{my_company}` `{note}`.

For texts that send *without* a draft to confirm, see reminders below.

## Appointment reminders

Texts sent **from your own iPhone number, in the existing thread**, on a schedule, about meetings booked on your GoHighLevel calendars. The whole point is that they read as if you typed them — same number, same thread, no CRM shortcode.

A rule is one reminder: how far ahead, optionally pinned to a wall-clock time ("the day before at 5pm"), and what it says. Scope them by calendar, pipeline and stage. Templates take variables (`{first_name}`, `{meeting_time}`, `{meeting_day}`, `{meeting_link}`, `{business_name}` …) all resolved from the local database, so composing never waits on an API.

### It's an errand, not a cron job

This is the part worth understanding. **A cron job that fires while the laptop is shut simply did not happen**, and nothing remembers that it should have.

So reminders are **materialised ahead of time**: the finished text is written into a queue with a due time, and a separate pass sends whatever is due. That pass runs on a timer, **on wake from sleep**, on network reconnect, and at launch. A reminder that came due at 8:45am while the Mac was closed goes out when you open the lid at 11.

But "around that time" has a limit, and **the limit belongs to each rule**. A day-before nudge is happily hours late. *"Your meeting starts in 15 minutes"*, delivered three hours afterwards, is worse than silence. So every rule carries its own grace window; past it the message is marked **too late** and never sent — and shows up as such rather than failing quietly.

**Quiet hours are the recipient's**, using the detected timezone. They clamp asymmetrically: too late in the evening moves earlier, too early in the morning moves later, but **never past the meeting itself**. A 15-minute warning for an 8am call goes out at 7:45 rather than being deferred to 08:00 and arriving after the call began.

If a contact's timezone is **unknown**, the reminder is held rather than sent — a message worded in the wrong clock reads perfectly and is exactly how someone misses a meeting by an hour.

### Everything ships off, behind several independent brakes

- **Master switch** off by default — nothing is queued or sent
- **Send without asking** off by default — every queued text waits for you to press Send. Run it this way for the first week
- **No calendars watched** by default — a default that guessed would text whoever was booked on the wrong one
- **A daily cap** (50) on messages actually sent, as a hard stop against a bug that queues hundreds
- **One message per rule per appointment, ever**, enforced by a database constraint — so a re-sync, a second window and a wake-from-sleep racing each other cannot double-text anyone
- Cancelling or deleting a booking **cancels anything still queued** for it

### Delivery is confirmed, not assumed

Telling macOS to send a message and getting "success" back means Messages *accepted* it — **not that it was sent**. That gap isn't theoretical: in testing, three messages to a real non-Apple mobile all reported success and all three sat undelivered with `error = 22`, which means *the number isn't registered with iMessage* — true of most business mobiles.

So every send is now verified against Apple's own database before it's called sent. If iMessage failed, it **falls back to SMS**, which is what actually reaches a cold mobile. The app also remembers what worked: for a number you've texted before, it leads with whichever service carried the last successful message, so you don't leave a red "Not Delivered" bubble in the thread the recipient is about to reply in.

macOS exposes **three** transports — SMS, iMessage and **RCS** — and RCS is not niche: it's what an Android recipient gets, and a scraped business mobile is as likely to be Android as anything else. All three are handled, with **SMS always the final fallback** because it's the only one that reaches everyone. Note that SMS is the only transport with **no delivery receipt** — anything reading "delivered" as truth will under-report every SMS ever sent.

## Activity — what *they* did

The inverse of everything else: not what you did, but **what people on your lists did**. Every text and call from your iPhone, matched to a lead by number, in one reverse-chronological feed.

It answers the two questions your phone can answer and your CRM cannot: *did the number I dialled ring back*, and *has anyone on my list texted me*. A **called back** badge marks an inbound call from someone you rang first. **Waiting on you** collects everyone who's reached out and not been dealt with. You can read the thread and reply without leaving the app.

Both of Apple's databases are opened **read-only** — nothing is ever written back to them. By default **only rows matching someone on a list are stored at all**: a text from a friend is read, found to match nobody, and discarded rather than filed in a cold-call database.

Requires **Full Disk Access**. Without it this page is empty and everything else works.

## Outbound — the GoHighLevel work queue

*Optional. Skip this entirely if you don't use GoHighLevel.*

GoHighLevel is a good source of truth for what a lead **is**. It's not good at telling you what you **owe**. So every in-scope lead carries one computed state and one due date:

```
                     ┌─────────── monitored tag or stage ───────────┐
                     ▼                                              │
  new ──▶ OWED ──▶ (you call) ──▶ WAITING ──▶ due date passes ──▶ OWED
            │                        │
            │                        └─▶ they reply / book ──▶ EXITED
            └─▶ attempts exhausted ────────────────────────▶ EXITED (retired)
```

- **owed** — due now or overdue. This is the call queue.
- **waiting** — touched, next touch scheduled.
- **exited** — no longer needs follow-up, **and it records why**.

A lead is in scope when it carries a monitored tag or its opportunity sits in a monitored stage, re-evaluated on every sync — so removing a tag in GoHighLevel removes it from the queue, and the CRM stays the source of truth.

**Exits**, in priority order: do-not-call · an exit tag · an exit stage · a success disposition · attempts exhausted (*retired*, optionally tagged so the exit is visible in the CRM too) · falling out of scope entirely.

**The cadence engine** is what closes the hole described up top. On every logged call the app **always** sets a next-touch date — from your follow-up field if you filled one in, otherwise from a per-disposition cadence table that's aware of how many attempts you've already made (a first No Answer comes back in 4 hours, the fourth in a week, the fifth retires the lead). Attempts **reset to zero** whenever you actually reach a human. Every value is editable in Settings.

Views: **Due now**, **Overdue** (oldest first), **New**, **Replied**, **Scheduled**, **Exited** (with reasons, so you can audit what left and why). The nav badge counts what you **owe**, not what arrived — "3" means three calls waiting, which is the number that should make you open the tab.

Sync is two-way and everything it writes is **off by default and individually switchable**: call notes, tags, opportunity stage moves, custom-field mirroring, and filling in a contact's timezone where the CRM's field is empty (gap-filling only, once per contact, never over an answer it already has). Writes go through a queue with retries, so a failed API call never loses a logged call.

## Stats

**Today / this week / this month / all time**, each showing dials, contacts, conversations, rejections and successes, plus contact rate, conversation rate, and **success rate measured against conversations** — your actual close rate on people you got to speak with, rather than a number diluted by voicemails. Plus a 30-day stacked chart, a full disposition breakdown, pipeline counts, and per-campaign performance. Scope the whole page to cold calling, outbound, or both.

### And separately: what the phone actually did

A second scoreboard reads your Mac's call history rather than what you remembered to log: numbers dialled, how many connected, how many lasted long enough to be a real conversation, inbound calls, and **how many people rang you back**.

The two never quite agree, and the page **says so directly** — it reports dials the phone made, calls you logged, and how many it could match, so "23 dialled without a disposition" is visible rather than something you deduce.

Two details, both learned the hard way against real data:

- **`answered` is only ever set on incoming calls.** Across 2,042 calls on the development machine, all 760 outgoing ones report `answered = 0` — including the 648 that plainly connected. Taking that at face value reports a **0% connect rate on every cold call ever made**. Outbound connection is derived from duration instead.
- **"Connected" and "talked to someone" are different.** A four-second connect is a voicemail greeting. Both numbers are shown, with the conversation threshold (30s) named explicitly.

## Follow-ups and Todoist

Setting a next action creates a follow-up locally and, with a token configured, a **Todoist** task in your chosen project — phone, website and Google profile link in the description, your date/time as the due date. Todoist then syncs on to your Outlook calendar if you have that wired up.

Sync failures never lose a call: the call is committed first, the task is stored locally, and the Follow-ups page offers a retry. **With no token set everything still works** — follow-ups just stay local. Completing one here also closes it in Todoist.

---

## What the Mac app adds

Every one of these is a toggle:

| | |
|---|---|
| **Menu bar item** | Today's dial count without switching windows; turns green while you're on a call; closing the window leaves the app running |
| **Global shortcut** | `Control+Alt+D` brings the dialer forward from any app |
| **Follow-up notifications** | Native reminders when a follow-up comes due, plus a Dock badge |
| **Watched folders** | New `.xlsx`/`.csv` scrapes in OneDrive, iCloud or any folder are offered for import |
| **Google Drive** | Read-only OAuth to pull lead lists from Drive; the token is encrypted in your Keychain |
| **Deep links** | `pumpkindialer://lead/42` opens straight to that lead, so Todoist links round-trip |
| **Automatic backups** | To a cloud-synced folder, no setup |
| **Auto-update** | Background download, installed on next launch |

**It keeps working with the window closed.** Every background worker — the CRM poller, the device sweep, the reminder queue — normally gets started by the open page making a request. Close the window to the menu bar, or launch hidden at login, and nobody ever makes that request: no timer is installed and the app sits there doing nothing while looking perfectly healthy. So the app pings them itself, on a slow heartbeat plus the three moments that actually matter — **wake from sleep, network reconnect, and launch** — each of which is a moment when work has piled up and no timer was running.

## Permissions

macOS asks on first launch, staggered across launches rather than stacked (two modal dialogs at once is how somebody dismisses both without reading either). *Settings → This Mac* reports the state of each.

| Permission | What breaks without it |
|---|---|
| **Automation** | Everything. Calls, texts and browser tabs all fail silently |
| **Accessibility** | Calls start but **never connect** — this is the confusing one |
| **Full Disk Access** | *Optional.* Activity and phone-side stats are empty. Everything else works |

**Full Disk Access is different from the other two:** there is no API to request it and no entitlement that grants it. You switch it on by hand in *System Settings → Privacy & Security → Full Disk Access*, and macOS usually needs the app restarted afterwards. The app detects it by attempting a one-byte read and reading the error — and it distinguishes "not allowed" from "no such database" (a Mac never paired with an iPhone), because only one of those is fixable by clicking anything.

## Where your data lives

```
~/Library/Application Support/Pumpkin Mac Dialer/
  leads.db                 the database — everything you've done
  .env.local               API keys
  desktop-settings.json    the toggles above
```

One SQLite file. Copy it, open it in any SQLite browser, take it with you.

## Backups

The whole disaster-recovery story is "keep copies of that file somewhere else." *Settings → This Mac → Backups* sets the folder and how many snapshots to keep (default 30), with a **Back up now** button showing when the last one ran and how big it was.

**Never point the live database at iCloud Drive, OneDrive or Dropbox.** A live SQLite database in WAL mode is three files plus advisory locks; sync daemons copy them at different moments and don't honour the locking, and iCloud will additionally evict and re-materialise a file underneath a running process. The result is a corrupted database or silently dropped calls, usually discovered long afterwards.

**Snapshots** are safe because they're a different kind of thing — inert, closed, single files, written inside a read transaction so a snapshot taken mid-call is a consistent point-in-time image rather than a torn copy. Each is written to a temporary name and renamed into place, so the sync daemon never sees a half-written file. Backing *those* up to a cloud folder is exactly right.

## Privacy

- **No account, no server, no telemetry.** Nothing about your leads or calls leaves your Mac.
- **Apple's Messages and call-history databases are opened read-only.** Nothing is ever written back to them.
- Messages and calls that **don't match anyone on your lists are discarded**, not stored.
- The only network traffic is the integrations you configure (GoHighLevel, Todoist, PhoneValidator), plus an update check against this repository.
- API keys live in a file in Application Support, are never sent to the browser (a saved key renders as its last four characters), and are refused for editing unless the request comes from the machine running the app.

---

## Files in each release

| File | What it is |
|---|---|
| `*.dmg` | The installer — **this is the one you want** |
| `*-mac.zip` | Used by the in-app updater, not meant for manual download |
| `latest-mac.yml`, `*.blockmap` | Update metadata and differential-download indexes |

This repository holds **binaries only**; the source is private.
