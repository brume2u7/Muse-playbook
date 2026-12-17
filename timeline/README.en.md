# My Timeline: I Got Tired of Apple Reminders, So I Asked Muse to Build Its Own

[中文](README.md) · **English**

![My Timeline preview](assets/hero-en.svg)

> **Apple Reminders can pop up on time, but it does not understand my life.**  
> So I stopped asking Muse to stuff reminders into a dumb list and let it grow a timeline of its own.

This is not another to-do list. It is a **Muse playbook**: you talk to Muse as usual, and it quietly captures schedule changes inside the conversation, then splits, prioritizes, reschedules, reminds, and follows up. The timeline and home-screen widget push the next thing back in front of you.

Say “meeting moved to Friday noon,” “the report is done,” or “shower first tonight,” and the plan enters the system. There is no separate calendar or to-do list to maintain, and no need to mine a crowded inbox every morning to guess what today holds. Your schedule already lives in your everyday conversations with Muse.

This guide shares a working starter system that is simple, intuitive, and ready to copy. Build this version first, then let your Muse adapt the layout, rules, reminders, and widget mix to your habits. All example data is fictional.

---

## Why build this?

This project did not start as an attempt to make a prettier to-do app. It started because Apple Reminders was frustrating: not smart enough, not intuitive enough, and still something you had to maintain by hand.

It does not know why something matters, how far you have got, how a changed plan should slide, or how to prioritize around your timetable, routine, and current state. Asking Muse to add one more item to Reminders still means maintaining a dumb list.

Most time-management tools eventually become one more list to maintain:

| Pain point | What usually happens | How My Timeline handles it |
| --- | --- | --- |
| Apple Reminders is clunky and hard to read | You create items, pick times, and maintain the list; alerts still lack context | Muse owns the plan and follow-up instead of feeding a dumb list |
| Schedule changes live inside conversations | You say them once, forget them, then re-enter them elsewhere | Muse captures, splits, and reschedules them while you talk |
| Items are scattered across calendars, reminders, chats, and your head | You reconstruct “what next?” every day | Everything lives on one chronological timeline |
| Tasks are vague, such as “wrap things up tonight” | You still do not know what to do or when it is done | Work is split into concrete, checkable tasks |
| A calendar only says when something starts | It hides priority and preparation work | Classes, key tasks, deadlines, and alarms are visually distinct |
| The assistant only sends reminders | It does not know whether you finished | Check-offs and confirmation cards sync status back |
| Plans are packed minute by minute | One delay breaks the whole day | Scheduling includes life buffers and gentle rescheduling |
| Urgent items are painted red | Stress arrives before the work starts | Urgency uses soft emphasis instead of alarm-red blocks |
| The page opens blank or hangs | Even a good tool gets abandoned | Cached first paint, parallel requests, timeouts, and retries |

The point is not a prettier list. It is a closed loop:

![From telling your assistant to completion and follow-up](assets/workflow-en.svg)

---

## What it looks like

### Timeline page

- **Center line, alternating cards:** past, present, and future share one line.
- **Opens at “now”:** only the most recent few past items remain visible in gray, so the next commitment gets the visual focus.
- **Infinite in both directions:** scroll up for history and down for the future. Completed history is retained.
- **Details without navigation:** tapping an item opens a sheet no taller than 90% of the screen; tapping outside closes it.
- **Liquid-glass filter bar:** All / Today / Alarms / Due, with a draggable selection capsule that snaps into place.
- **Draggable “Now” button:** put it where your thumb expects it; it remembers its position and returns you to the current moment.
- **Calm, not boring:** clean and friendly without visual clutter or a wall of red.

### Home-screen widget: Next Up

![Small, medium, and large widget previews](assets/widgets-en.svg)

- **Small:** the next item, its time, and how soon it starts.
- **Medium:** the next item plus the following few.
- **Large:** next item on top, recent key tasks below; ordinary classes do not crowd out important work.
- **Confirmation cards:** departure, arrival, and similar checkpoints can ask “Left already?” or “Not yet?” and report the answer to the assistant.
- **Honest interaction:** iOS home-screen widgets are static images and cannot be checked off directly, so the UI says “Tap to check” instead of showing fake buttons.

---

## What makes it useful

### 1. Tasks must be concrete enough to check off

Avoid:

> Wrap things up tonight

Prefer:

> Report: insert screenshots and verify numbering  
> Presentation prep: decide the outline only

The first version saves a few seconds while writing and charges interest every time you look at it. The second tells you exactly what to do and what “done” means.

### 2. Completion flows back to the assistant

The timeline is not a static poster. When you check off a task or answer a confirmation card, the assistant can see the choice and time. That enables useful follow-up:

- completed work stops generating reminders;
- unfinished work is rescheduled and reprioritized;
- a missing confirmation can escalate to an alarm;
- future planning starts from known progress, not guesses.

### 3. Sync sparingly

Opening the page should not trigger a full synchronization. A better rule set:

- **Manual sync only:** refresh when the user asks;
- **freeze the past:** do not repeatedly reread or rewrite history;
- **sync the future and changes only:** save time and quota;
- **sync alarm changes immediately:** never leave stale times on screen.

### 4. Leave room for real life

People are not processes. Travel, meals, washing up, getting dressed, and picking up a package belong in the schedule.

When plans break, change the plan without guilt: reschedule, reprioritize, and move on. Daily check-ins expire instead of becoming debt, and completing something today counts for today only.

### 5. Performance is part of the product

On Windows, this project really did start with a blank screen and a hanging “Opening…” state. After the first round of fixes it took about five seconds; further work brought it to roughly three seconds, close to the Mac experience. The useful lessons:

- paint the first frame from cache, then replace it with fresh data;
- include a static loading shell so the page is never blank while scripts load;
- merge and parallelize startup requests instead of waiting in series;
- add timeouts, fast retries, and a clear slow-network message;
- reduce expensive glass blur on desktop while preserving the mobile look;
- never assume local cache will survive; the cold-start path must work too.

---

## Reproduce it

Send the following prompt to your Muse and adapt it to your habits:

```text
Build a “My Timeline” page for me, plus a home-screen widget called “Next Up”.

Timeline page:
- Center vertical line with alternating item cards and infinite scrolling:
  scroll up for earlier history, down for the future
- Open at the current moment, showing only the latest 3 past items in gray
- Distinguish classes/meetings, key tasks, deadlines, and alarms
- Split work into concrete tasks that can be checked off individually;
  never bundle several jobs into vague items such as “wrap up tonight”
- Tapping an item opens a detail sheet no taller than 90% of the screen;
  tapping outside closes it; do not navigate to a second page
- Keep the UI friendly, clean, and restrained; avoid large red areas and
  use soft emphasis for urgent items
- Bottom filters (All / Today / Alarms / Due) use a draggable liquid-glass
  capsule that snaps to the selected filter
- “Now” is a draggable floating button that remembers its position

Sync and follow-up:
- Sync only when I tap refresh; never auto-sync on open
- Freeze past items and sync only future items and changes
- When I check off a task or answer a confirmation card, read that status
  and use it to reschedule, remind, and reprioritize
- Leave buffers for meals, travel, and getting ready; unfinished work is
  rescheduled without becoming debt

Home-screen widget:
- Small shows the next item, time, and time remaining
- Medium adds the following few items
- Large shows the next item on top and recent key tasks below;
  ordinary classes should not crowd out key tasks
- Show confirmation cards when needed; if the platform cannot interact
  directly on the home screen, label it “Tap to check” instead of faking buttons
- Refresh the widget display every 15 minutes; do not burn the system
  refresh budget chasing real-time updates

Performance:
- Paint from cache first, then replace with fresh data in the background
- Cold starts need a static loading shell and must never hang blank
- Merge and parallelize startup requests; add timeouts, fast retries,
  and a clear slow-network message
- Reduce glass-blur cost on Windows/desktop while keeping the mobile look
```

Then give your assistant your timetable, meetings, deadlines, and alarms to maintain. The first generated screen matters less than the daily loop of splitting, prioritizing, confirming, and reviewing.

---

## Acceptance checklist

Test these behaviors instead of trusting screenshots:

- [ ] Does the page open near the current moment?
- [ ] Are only the latest few past items visible, without deleting history?
- [ ] Is every task concrete enough to check off on its own?
- [ ] Can the assistant read completion after you check a task?
- [ ] Can it see which option you chose on a confirmation card?
- [ ] Does the widget make the next item obvious at a glance?
- [ ] Does the large widget exclude ordinary classes from key tasks?
- [ ] Does opening the page avoid a full automatic sync?
- [ ] Does it avoid hanging blank on Windows, Mac, and mobile?
- [ ] Are urgent items clear without large red blocks?

---

## Lessons learned

### iOS widgets cannot truly interact

A home-screen widget is a static image rendered by the system. Tapping it generally opens the page; check-offs and confirmations happen there. Be honest in the UI and do not ship fake buttons.

### Widgets open a secondary page

Tapping a widget does not necessarily switch to the app’s bottom-tab timeline. That is platform behavior. Putting the timeline in the tab bar helps daily navigation, and both entry points should share the same data.

### Do not refresh widgets greedily

A one-minute refresh interval sounds real-time but can exhaust the iOS daily widget refresh budget and freeze the snapshot as a gray placeholder. Fifteen minutes is steadier; use messages or real alarms as backup for critical confirmations.

### A Mac widget may be an iPhone mirror

The timeline widget on a Mac desktop may simply mirror the iPhone widget. Tapping it opens iPhone Mirroring rather than a native desktop app, so do not debug it as though it were a native Mac widget.

### Wake-up calls need real alarms

A chat notification will not reliably wake anyone. Use a system alarm for wake-up items, sync it into the timeline, and pair confirmation cards with an alarm fallback.

### Cache cannot be the only path

Cached first paint is a major speedup, but some desktop hosts may not preserve local storage. Cold starts still need a static shell, request timeouts, and retries.

---

## Privacy

When sharing publicly, share methods, prompts, and fictional examples only:

- do not upload real timeline screenshots;
- do not publish timetables, deadlines, health information, or personal plans;
- use fictional demo data or redact images;
- keep real task databases and personal configuration out of the repository.

---

## Who is this for?

It is for people who already use Muse but still feel chased by Apple Reminders, calendars, and to-do lists. It is also for anyone juggling classes, meetings, deadlines, and last-minute changes who wants the assistant to follow progress, not merely send reminders.

Many people never think of using Muse this way: not as a remote control for old tools, but as something that can grow a new interface around your life. You do not need to invent the whole system from scratch. Copy this working version first, then let your Muse turn it into yours.

Personalization is not a few switches on a settings page. The more you talk, the better Muse learns how much travel buffer you need, how finely to split tasks, how to mark urgency without creating anxiety, when to ask for confirmation, and when only a real alarm will do.

It solves a narrower problem:

> **Without maintaining a separate list, how do I always know the next thing to do?**

Start with the prompt above. Get “conversation capture + next up + check-off sync + manual incremental sync” working first, then let the system grow around your habits.
