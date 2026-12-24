# Habit schedules, recurrence and reminders

## Summary

The existing Habbits model assumes all calendar days are eligible opportunities, one completion per habit per local date, and one optional daily reminder time. Scheduling changes the meaning of streaks, completion percentages, historical corrections and notification delivery. It is a domain change, not just another form field.

The primary proposal is three clearly distinguishable target modes: daily, fixed weekdays, and flexible weekly quota. For the first two, a calendar occurrence rule generates eligible dates. The quota instead counts completions in a period, so it requires a different progress calculation. A separate reminder choice determines when Zarya attempts to prompt a person. RFC 5545 is useful as a recurrence-language model, but does not define whether a habit has been achieved, when its streak breaks, or whether notifications actually arrive.

These are proposed product options, not validated Zarya customer requirements.

## Existing behavior and what changes

| Concern | Current Habbits implementation | Scheduled habit implication |
|---|---|---|
| Completion | At most one completion for `(habit, localDate)`. Toggle inserts or removes that completion. [DAO](../../../../habbits/lib/data/services/database/habit_dao.dart) | Preserve uniqueness for ordinary daily/weekday habits and weekly quota. Multiple repetitions in a day would need another model. |
| Streak | Consecutive completed local dates ending today or yesterday. [streak.dart](../../../../habbits/lib/domain/streak.dart) | Fixed weekdays count consecutive due opportunities. Flexible quota needs consecutive successful periods, not days. |
| Percentage | Up to 30 calendar days since first completion, excludes unchecked today. [completion_stats.dart](../../../../habbits/lib/domain/completion_stats.dart) | Count due opportunities within the same calendar interval for fixed schedules. Quota success needs a labeled weekly metric. |
| History | 14-day strip, six-week heatmap, 30 days editable. [recent_days.dart](../../../../habbits/lib/domain/recent_days.dart), [heatmap.dart](../../../../habbits/lib/domain/heatmap.dart) | Off-schedule, future, missed, skipped, completed and pending opportunities require distinguishable states. |
| Reminder | Single wall-clock time, 14-day expansion, skip today's already-completed or elapsed time, nearest 64 candidates across habits. [reminder_schedule.dart](../../../../habbits/lib/domain/reminder_schedule.dart) | Candidate dates come from the reminder policy and habit schedule; rescheduling must remain deterministic. |
| Today | Local date ticks at midnight or resume. [current_day.dart](../../../../habbits/lib/ui/core/current_day.dart) | A single current-day definition remains essential. Choose an explicit schedule zone for cross-device sync. |
| Import/export | Versioned JSON snapshot, replace-all validation. [backup_codec.dart](../../../../habbits/lib/domain/backup_codec.dart) | Add schedule revisions, exception events and reminder preferences to the backup contract; absence of a schedule should migrate as daily. |

Existing source and tests provide evidence for implemented behavior. They do not prove demand for new modes.

## 1. Three different scheduling questions

A habit schedule can specify **when it should happen**, **how often it should happen**, or **when the user wants a prompt**. These overlap in the daily case but differ on real routines:

- "Read on Mondays, Wednesdays and Fridays" identifies exact dates.
- "Exercise three times a week" allows the user to choose any days; a missed Monday is not failure.
- "Remind me at lunch on workdays" specifies a cue and could apply to a daily or flexible target.
- "Water houseplants seven days after I last watered them" is completion-relative recurrence, not a calendar schedule. Nooka already uses completion-relative recurrence for dormant tasks. [Nooka recurrence](../../../../nooka/lib/domain/recurrence.dart) This may be a useful future variant for maintenance tasks, but it does not share the same semantics as habits formed by consistent cues.

Initial prototype modes should be compared side-by-side.

| Mode | Example | Due calculation | Progress and streak |
|---|---|---|---|
| Daily | Read every day | One eligible local date each day | Completed days / eligible days; daily streak |
| Fixed weekdays | Run Mon/Wed/Fri | One eligible local date on selected weekdays | Completed opportunities / opportunities; streak measured in opportunities |
| Flexible quota | Exercise 3 times per week | An open weekly period with remaining target | 2/3 during open week; streak measured in closed successful weeks |
| Completion-relative | Water every 7 days after completion | Next occurrence from prior completion | Time until next opportunity; separately evaluate fit with habit tracker |
| Advanced RRULE | First Monday each month | Calendar recurrence generator | Same fixed opportunity model; UI burden and rare frequency should be tested |

Fixed weekdays and flexible quotas should appear as different choices rather than one generic recurrent schedule. A prototype should explicitly demonstrate what happens on Saturday after completing Monday, Wednesday and Friday, and on Friday when the flexible target remains underfilled.

## 2. RFC 5545 and practical recurrence

The [iCalendar standard, RFC 5545 §3.3.10](https://www.rfc-editor.org/rfc/rfc5545#section-3.3.10) defines a recurrence rule as a frequency plus optional constraints, including an interval, weekdays, month days, and stop conditions. It is a calendar occurrence generator, not a completion-tracking standard.

Typical representations:

```text
DTSTART;VALUE=DATE:20260907
RRULE:FREQ=DAILY
```

```text
DTSTART;VALUE=DATE:20260907
RRULE:FREQ=WEEKLY;BYDAY=MO,WE,FR
```

```text
DTSTART;VALUE=DATE:20260907
RRULE:FREQ=MONTHLY;BYDAY=1MO
```

DTSTART identifies the first recurrence instance and anchors interval numbering. A start date should match the rule; the standard leaves inconsistent start/rule behavior undefined. `WKST` changes the week boundary for some recurrence expansions, including multi-week intervals. `COUNT` and `UNTIL` limit recurrence and are mutually exclusive. [RFC 5545 §3.8.5.3](https://www.rfc-editor.org/rfc/rfc5545#section-3.8.5.3)

The recurrence set unions inclusion dates from RRULE/RDATE and subtracts EXDATE. Exclusions take precedence and duplicate occurrences are ignored. [RFC 5545 RDATE](https://www.rfc-editor.org/rfc/rfc5545#section-3.8.5.2), [EXDATE](https://www.rfc-editor.org/rfc/rfc5545#section-3.8.5.1). An invalid instance, such as monthly on the 31st in February, is skipped rather than clamped; this differs from Nooka's completion-relative monthly calculation. RFC recurrence examples provide interoperability test cases rather than a user-facing prescription.

A weekly quota is intentionally not an RRULE. It specifies a cardinality within a period but leaves the occurrence dates free. Multiple recurring events also do not express "three any days per week". Keep a distinct quota representation. A restricted internal model can generate the subset of valid RRULEs while presenting understandable controls. If interoperable calendar export matters later, round-tripping full arbitrary imported RRULEs requires decisions about unsupported combinations, recurrence start, end dates, time zone definitions and duplicate instances.

Candidate schedule shape:

```text
ScheduleRevision
  revisionId
  habitId
  effectiveFromLocalDate (inclusive)
  kind: fixed | weeklyQuota
  fixed:
    startsOn
    frequency: daily | weekly
    interval
    weekdays
  quota:
    weekStartsOn
    minimumCompletions
  scheduleTimeZonePolicy
```

Do not require an editable textual RRULE in the initial user experience. Use familiar weekday chips and a date preview. Advanced recurrence can be explored after the basic modes prove useful. Persisting a canonical limited rule, or typed parameters plus generated RRULE, are reversible technical choices provided history uses effective dates and the semantics remain explicit.

## 3. History, denominator and streak

For a fixed schedule, derive each historical date's eligibility from the schedule revision effective that day. A due date is completed if a matching habit completion exists. Today is pending until it is completed or the day ends, matching the current daily streak grace. Non-due days are neutral, not blank failures. Use explicit labels such as "3 scheduled completions in a row", because "3-day streak" would mislead.

Example with Mon/Wed/Fri, all dates in one week:

| Date | State | Consequence |
|---|---|---|
| Mon | Done | Opportunity streak 1 |
| Tue | Off schedule | Streak 1 |
| Wed | Done | Opportunity streak 2 |
| Thu | Off schedule | Streak 2 |
| Fri (open) | Pending | Streak remains 2 until day closes |
| Fri (closed, missed) | Missed | Streak 0 |
| Sat | Off schedule | No new miss |

Completion percentage: the daily baseline takes a 30 calendar-day window anchored by first completion and excludes open, unchecked today. Retain the calendar window, counting due opportunities within it; use an explicit start-date policy. For a schedule of three days/week, eligible opportunities may be 12 or 13 within a rolling 30-day window, not 30. If nothing is due in the window, show an unavailable metric instead of dividing by zero. A concern: anchoring at first check is the existing rule, but for future schedule enrollment the first eligible due date may be a better denominator anchor and should be tested separately. Preserve prior daily histories under their original rule.

For flexible quotas, the period is the unit of success:

- Open week shows count achieved / target. Additional completions can be recorded after success but avoid progress bars exceeding 100%; show 4/3 as an optional over-target count.
- Completed weeks are successful when their target was reached. An underfilled open week should not prematurely break the streak. A successful current week may extend the streak or be shown provisionally; choose consistency with daily streak grace.
- For a weekly quota of 3, 2/3 this week is incomplete and one cannot yet conclude failure.
- Once the week closes, 2/3 is a missed target. A weekly streak tracks successful weeks.
- If the target is edited midweek, apply next full period by default, or ask whether the user intends a prorated/current week change. Avoid silently creating a new denominator after the user performed the behavior.
- Keep fixed opportunity completion percentage and quota attainment separate in analytics. A cross-habit summary should not combine "percent of scheduled days" and "successful weeks" as though they are one unit.

## 4. Schedule changes, exceptions and correcting history

An edit from daily to Mon/Wed/Fri should normally apply prospectively on a user-confirmed date. Prior daily due dates and recorded misses remain interpretable; historical stats do not accidentally improve because dates were erased from the denominator. Effective-dated schedule revisions are a practical representation of that decision. Treat conflicting revisions in sync as an independent product/architecture question, with deterministic revision selection, explicit boundaries and preserved completion events.

Alternatives:
- **Immediate revision of all history:** simple data model but historical metrics change under the user. Could be useful if correcting a mistakenly set schedule, provided impact is previewed explicitly.
- **Prospective changes:** balances honest history and normal editing; has the additional revision model and edge cases for backfills.
- **New habit:** clean split but fragments historical identity. Useful for genuinely changing the routine's meaning rather than merely the schedule.

Exceptions should distinguish why an opportunity did not occur. A manually excused date or pause could bypass the denominator and keep the streak, while missed and pending dates remain distinct. Do not equate deletion of a completion with a skip. EXDATE models an excluded recurrence date but cannot explain why the user excluded it. A skip action therefore needs its own semantic record even if it is serialized to EXDATE for calendar interoperability.

Off-schedule performance is another independent question: allow recording as a bonus date, or restrict completion to due days? A bonus completion preserves true behavior without automatically repairing a missed scheduled opportunity. For fixed schedules, distinguish completion evidence from credit toward target. For flexible weekly quotas, any calendar date within the period may count. For pauses, decide whether completion on paused dates is allowed and whether those completions count toward total history.

## 5. Notifications, recurrence and reliability

A schedule answers when a behavior is due. A reminder answers when a device attempts to prompt the user. Completion, pause, graduation, schedule change and permission state can all alter planned notifications.

### Native iOS

Apple's [UNCalendarNotificationTrigger](https://developer.apple.com/documentation/usernotifications/uncalendarnotificationtrigger) schedules notifications using date components and can repeat. Apple's [Scheduling and Handling Local Notifications](https://developer.apple.com/documentation/usernotifications/scheduling-a-notification-locally-from-your-app) describes specifying content and trigger then scheduling a request; permissions and system settings govern presentation. [Asking permission](https://developer.apple.com/documentation/usernotifications/asking-permission-to-use-notifications) describes requesting authorization.

Apple documents that a repeating request is rescheduled by the system after delivery. A simple weekly reminder can map to calendar components, but repeated requests are less convenient for selectively suppressing completed dates, pauses, exceptions, custom reminder revisions and graduated habits. The existing Habbits bounded one-shot schedule is a plausible starting point. The 64 pending request cap is explicitly encoded in existing source; it should be rechecked against the OS and actual Flutter plugin during engineering validation. A finite horizon needs replenishment when the app is opened/resumed or its data changes; do not promise indefinitely unattended delivery.

### Android

Android's [Schedule alarms](https://developer.android.com/develop/background-work/services/alarms) distinguishes inexact alarms, exact alarms, permission requirements, and power constraints. Since Android 4.4 repeating alarms are inexact. Exact alarm access may be restricted, and reboot requires reconsidering scheduled alarms. Android 13 introduces runtime notification permission. [Notification runtime permission](https://developer.android.com/develop/ui/views/notifications/notification-permission)

A recurrence interpreter plus one-shot alarm scheduling can support arbitrary chosen days. It does not guarantee delivery at a precise minute, particularly when power policy, permission or device manufacturer behavior intervenes. As reminders for a personal tracker may tolerate some delay, first establish user expectations before requesting exact-alarm privileges. Schedule reconciliation after reboot, time zone changes, device time changes, and permission changes needs real-device validation.

### Web

The browser [Notifications API](https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API) can display notifications with permission, and the [Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) can receive server messages through service workers. [Periodic Background Synchronization](https://developer.mozilla.org/en-US/docs/Web/API/Web_Periodic_Background_Synchronization_API) has limited availability and is not an exact local alarm scheduler. Apple’s [Web Push for Web Apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) describes home-screen web app push permission and service delivery. Later [Declarative Web Push](https://webkit.org/blog/16535/) can display notifications without running a service worker, but still relies on remotely sent push messages.

A static local-first web app cannot be assumed to provide reliable wake-up scheduling while closed, even if it can calculate recurrence dates and show in-app reminders. A server-based push scheduling component could send at intended times, subject to transport and OS conditions. That would be a distinct architecture trade-off. Until a tested implementation exists, describe web reminders as in-app or best-effort; do not claim native-equivalent delivery.

### Time zones and DST

RFC 5545 distinguishes floating time (no UTC/TZID), UTC and local time tied to TZID. [RFC 5545 §3.3.5](https://www.rfc-editor.org/rfc/rfc5545#section-3.3.5). For a daily habit such as stretching at 09:00 after breakfast, local wall-clock scheduling often fits user intent, while a global shared meeting follows a fixed time zone.

Choose one explicit schedule zone policy:
- **Device-local date:** convenient on travel and in a UI, but two devices could disagree about eligible date at the same instant.
- **Habit's fixed zone:** deterministic due dates across devices; travel may shift desired cue time.
- **User-selected home zone:** coherent same account on several devices; need a deliberate way to move home zone and preserve history.

For data sync, preserve date-only day identity with a declared rule and optionally an event instant for audit. Avoid deriving local dates by adding milliseconds to UTC midnight. For reminder times crossing a spring-forward gap or fall-back fold, choose first valid following local time or another documented policy; fire at most once per logical occurrence. Verify actual platform plugin behavior on both DST transitions.

### Reminder UI alternatives

1. **Follow habit schedule** (default concept): a user chooses one time; fixed-date schedule generates reminders only on due days. Suppress today if done.
2. **Custom reminder days**: separate weekday picker and optional time, with preview of upcoming prompts. A non-due reminder should be identified as a cue, not a new due opportunity.
3. **Quota pacing**: remind on chosen days while quota is unmet, then suppress remaining reminders in the period. If quota is reached and reverted, recompute.
4. **No reminder/context cue:** allow a person to record "after breakfast" as a descriptive implementation intention and enable reminders independently.

Multiple reminders per day require an explicit future choice. For personalized notification text, consider how it changes lock-screen privacy and scheduling payload updates. Notification suppression in distributed, offline clients is best effort unless a cross-device coordination design is built and its cost justified.

## 6. Behavioral evidence and boundaries

Research question: are users better served by fixed days, flexible quotas, or both? Do not infer this answer solely from recurrence engine capability.

The earlier Habbits research cites Lally et al.'s longitudinal study [How are habits formed: Modelling habit formation in the real world](https://doi.org/10.1002/ejsp.674). It tracked daily self-chosen actions in consistent contexts and found substantial variation in time to approach automaticity; missing one opportunity did not materially alter the observed formation trajectory. Its design does not establish that skipped weekly schedules, quota-based tracking or complex RRULE recurrence strengthen habits more than daily fixed routines.

[Beshears et al., Creating Exercise Habits Using Incentives: The Tradeoff between Flexibility and Routinization](https://pubmed.ncbi.nlm.nih.gov/35001975/) compared incentive policies tied to a rigid versus flexible exercise window. That experiment is relevant to scheduling flexibility but exercise incentives over a limited intervention and a daily window are not the same as a weekly quota or local-first habit tracker. The prototype should separate a flexible window from a quota and measure perceived pressure, understanding, and re-engagement.

[Stawarz, Cox and Blandford, Beyond Self-Tracking and Reminders](https://doi.org/10.1145/2702123.2702230) investigated behavior cues and app mechanisms for habit formation. Reminders can support repetition while automaticity depends on context and behavior practice; notification timing alone is not evidence that a habit has formed.

The previous Habbits [graduation research](../../../../habbits/docs/research/habit-graduation.md) reviews alternative habit trackers, skip semantics and tracking abandonment. Those findings suggest testing explicit lapse handling and a positive graduation transition alongside new schedule modes, rather than automatically judging every unlogged date as failure.

## Product prior art (first-party behavior)

| Product | Published behavior | Design implication |
|---|---|---|
| Loop Habit Tracker | The project README describes flexible schedules (including three per week), a custom habit-strength score, and per-habit reminders. [Loop repository](https://github.com/iSoron/uhabits) | Frequency ratios and a gradual score are established alternatives to daily chains. |
| Loop Habit Tracker | The project's developer FAQ explains that choosing twice per week expresses frequency rather than requiring particular named weekdays; inferred checkmarks accommodate expected frequency. [Maintainer FAQ](https://github.com/iSoron/uhabits/discussions/689) | Two apparently similar schedules can mean different things. Explicitly label fixed weekdays and flexible quota; do not copy implied completions into Zarya's factual completion records. |
| Habitify | Its help center distinguishes daily-, weekly-, and monthly-based streak calculations, and describes skip as a way to avoid ending a streak. [Habitify streak help](https://intercom.help/habitify-app/en/articles/6113621-learn-about-streak-in-habitify) | Period-based streak labels and excused opportunity semantics can be understood as separate concepts. Test whether our own users predict their behavior. |

These sources demonstrate that products expose the alternatives. Their presence neither measures market demand nor proves that the underlying scoring policy helps users sustain habits.

## 7. Validation matrix

| Starting situation | Action | Candidate expected behavior to verify |
|---|---|---|
| Daily existing habit | Upgrade to scheduled data model | All dates retain existing daily eligibility and 30-day/stat behavior |
| Mon/Wed/Fri schedule | Complete Mon, advance Tue | Tuesday neutral, 1 opportunity streak, 100% due-day coverage |
| Mon/Wed/Fri | Leave Wednesday incomplete while open | Pending does not break streak until due-day closes |
| Mon/Wed/Fri | Miss Wednesday, complete Friday | New opportunity streak starts at 1 |
| Schedule revised Fri | Change to every day from Saturday | Prior week's due dates and metrics remain unchanged |
| Fixed schedule | Skip a due day explicitly | Candidate A neutral as exception; candidate B counts as miss. Ask preference; compare |
| Fixed schedule | Record extra Tuesday | Candidate bonus completion visible; does not create due opportunity or repair another date |
| Weekly quota 3 | Complete two days then advance to Sunday | Open week 2/3; previous successful week remains visible |
| Weekly quota 3 | Complete third day | Target reached; show success and suppress remaining optional reminders |
| Weekly quota 3 | End week with two | Week unsuccessful and streak breaks on boundary under proposed metric |
| Weekly quota 3 | Complete four distinct days | Show target met, extra credit optional; duplicates still disallowed per date |
| Monthly RRULE on 31st | Expand February | No date in February for standards-based rule; contrast clamped completion-relative behavior |
| Every second week | Change week-start convention | Occurrence grouping can change; keep explicit WKST |
| 09:00 Mon reminder | Mark done before 09:00 | Reconcile pending request; today should not fire if updated before delivery |
| Multiple devices | Finish habit on phone then offline tablet alerts | Explain eventual reconciliation and lack of guaranteed distributed suppression |
| Reminder at 02:30 | DST skip/fold | Document candidate wall-clock strategy and verify one logical occurrence |
| Graduated habit | View history and reactivate | No new due dates/prompts while inactive; resume has a new effective schedule revision |
| Device denied notifications | Enable reminder in app | Habit remains trackable; distinguish enabled preference from OS permission |

## 8. Proposed validation and prototype

Prototype alternatives using synthetic state and a reviewer-controlled clock:

- **S-A fixed schedule:** weekday chips, upcoming calendar, due-only streak and denominator. Compare whether users intuitively understand an off-day versus missed day.
- **S-B flexible quota:** target count and week start, weekly progress plus close-week transition. Compare the perceived freedom, urgency and comprehension against the fixed weekday alternative.
- **S-C reminder policy:** follow schedule versus separately selected reminder weekdays, preview next seven prompts; toggle completion and inspect suppression. Include explicit simulated delivery.
- **S-D revisions:** change an existing daily schedule midweek, compare prospective history preservation with retroactive correction. Show before/after metrics and prompt the user to choose the intended meaning.
- **S-E exceptions:** marked skip/pause versus miss and bonus off-day logging. Distinguish each in history and test whether the user can explain their influence on streak.

Discovery sessions should use actual examples: a weekday workout, medication-like routine with time sensitivity (without medical advice), weekly housekeeping, and an irregular hobby. Ask participants to predict whether Saturday, a missed Wednesday, a vacation, or a midweek schedule change affects the habit. Observe prediction accuracy, setup effort, preference and emotional reaction. For notification delivery, use a real-device technical spike with recurrence preview and controlled schedules, not a UI-only simulation. A short longitudinal pilot can observe continued behavioral performance and self-reported automaticity, whereas a single usability test only assesses comprehension and interaction.

## 9. Open decisions

1. Is daily plus fixed weekdays sufficient for first release, or is weekly quota central?
2. Do fixed intervals and quotas share the same habit entity and history screen, or do they merit distinct progress presentations?
3. Is the denominator anchored at first completion or schedule enrollment? How do first/last partial quota weeks count?
4. Are skip, paused and off-schedule completions valid? What is their effect on streak, calendar and achievements?
5. Does changing a schedule preserve the prior schedule revision or provide an explicit historical correction?
6. What is the canonical local-date and time zone policy when multiple devices cross midnight or the user travels?
7. Does a weekly quota use the user's locale week start or a configured stable week boundary?
8. Are reminders tied to due opportunities, separately scheduled, or adaptively suppressed based on quota progress?
9. Can the native implementations replenish their scheduling horizon without regular interaction? What delivery expectations are acceptable across platforms?
10. Does web require a push component, manual reconnection, or simply in-app reminder limitations?
11. Should advanced monthly/yearly recurrence and completion-relative intervals be a habit feature, or be handled as Nooka-style recurring tasks?
12. How do schedule revisions and exceptions merge under offline sync, and what happens to previously awarded achievements after a retrospective correction?

These decisions should remain hypotheses until user interviews, usability experiments and implementation spikes provide relevant evidence.
