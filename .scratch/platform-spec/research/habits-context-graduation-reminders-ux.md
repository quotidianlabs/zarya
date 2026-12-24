# Habit context, graduation, personalized reminders and interaction design

## Scope and evidence

This investigates four of the six habit opportunities raised for Zarya. The other research streams cover achievements and scheduled habits. The purpose is to develop testable product hypotheses from behavioral research, platform documentation, existing products and Habbits' own implementation.

The starting point is established Habbits behavior, not a claim that customers want these changes. Habbits currently tracks binary habit completions by local date, derives streaks and a rolling completion percentage, and schedules notifications on-device. Its schema has name, color, reminder time, sort order and creation time, but no description, graduation timestamp or custom reminder text. Completion history is a separate table with a cascade on deletion. [Domain vocabulary](../../../../habbits/CONTEXT.md), [database definition](../../../../habbits/lib/data/services/database/tables.dart). The previous [habit graduation research](../../../../habbits/docs/research/habit-graduation.md) is valuable existing investigation, but its proposed behavior has not been validated in Zarya.

### Candidate decisions summary

| Area | First prototype | Alternative | Key unknown |
|---|---|---|---|
| Habit context | Optional free-text description, visible in the detail view | Guided optional prompts for why, cue and place | Does the structure help people produce a usable plan? |
| Graduation | Explicit Mark acquired action, with retained history and reactivation | Move into maintenance without daily logging or reminders | What happens when tracking stops? |
| Reminder text | Current habit title, optional custom body and preview | Explicit private mode with generic notification and controls | Are meaningful custom reminders more useful than generic prompts? |
| UX | Action-first Today list with clear due/completed state | Compact habit cards with history and insights | What density and pacing help people complete the real action with confidence? |

Each row is proposed behavior. The research supports particular mechanisms or feasibility, not the outcome of these UI options.

## 1. Habit description and context

### Evidence from behavior research

- Gollwitzer's work on implementation intentions distinguishes a goal from a plan linking a recognizable situation with the response. A plan can specify when, where, and how the behavior will be carried out. This is a credible mechanism for cue-based planning, but a description field alone does not ensure the user forms or executes an implementation intention. [Gollwitzer, 1999, author-hosted paper](https://bpb-us-e1.wpmucdn.com/wp.nyu.edu/dist/c/6235/files/2019/02/gollwitzer-1999-implementation-intentions.pdf).
- In a randomized field experiment involving employees offered influenza vaccination, asking them to write down a date and a time increased vaccination by 4.2 percentage points relative to a 33.1% control rate. The context was a one-off vaccination decision, so this is evidence for an actionable planning prompt rather than a quantified prediction for recurring habits. [Milkman et al., 2011](https://pmc.ncbi.nlm.nih.gov/articles/PMC3127912/).
- In a four-week study and audit of 115 apps, Stawarz, Cox and Blandford found event-linked cues supported automaticity, while time reminders supported repetition but hindered habit development. Positive reinforcement did not help in their study. The short study and selected behavior constrain generalization to diverse Zarya habits. [Stawarz et al., CHI 2015](https://doi.org/10.1145/2702123.2702230).
- Lally et al. studied repetition of a chosen behavior in a consistent situation over 12 weeks; their results link consistent context with growing automaticity. A context cue such as finishing breakfast may be useful without an exact notification time. [Lally et al., 2010](https://doi.org/10.1002/ejsp.674).

A text description has multiple jobs that should be kept separate during discovery:

1. Intent: personal meaning or outcome, for example feeling calm or learning a subject.
2. Cue: a reliable event or setting, for example after lunch or arriving at work.
3. Action: the smallest clear behavior, for example read two pages.
4. Location or constraints: where, what equipment is necessary, an alternative when away.
5. Reflection: what happened over time. This is diary content, distinct from a habit-level description and from a focus-session note.

Storing motivation may help users reconnect with the original purpose, but the studies do not establish that a motivation field increases adherence. Some people may deliberately leave it blank. A cue can be textual without implying geolocation, automatic event detection or scheduling.

### Existing product patterns

Streaks advertises a note per day, distinct from the stable habit definition. Its listing describes interactive widgets, scheduled or flexible habits and timers. [Streaks product page](https://streaks.app/), [App Store listing](https://apps.apple.com/us/app/streaks/id963034692). This establishes available product conventions, not comparative effectiveness.

Habitify's migration guide distinguishes imported habit notes from reminder times and recurrence. Its [note guide](https://intercom.help/habitify-app/en/articles/6113627-how-to-use-note-to-write-journal) describes writing down motivations, diary entries and obstacles while tracking. These are personal reflections, so a separate stable plan is still a design question. [Habitify migration documentation](https://intercom.help/habitify-app/en/articles/12645937-how-to-import-data-from-the-streaks-to-habitify). The existence of note and recurrence fields in competitors does not establish that Zarya should make them mandatory.

### Prototype A: one optional description

The creation/edit form has a collapsible description text area, with optional hint “Why this matters, when or where I want to do it”. A habit card shows the task title and completion state, while detail shows the saved text. If helpful, display a short expandable preview in Today. Example: Read after morning coffee, at the kitchen table, to learn one idea before work. A blank description preserves today's behavior.

### Prototype B: optional guided plan

In the detail or second step of creation, offer separately editable optional labels:

- Why I want it.
- After / when (context cue).
- Where.
- I will do (a concrete action).

Show the resulting implementation intention and allow direct editing. A user can skip the fields. Do not equate time/location descriptions with an executable notification schedule. A scheduled alarm may be an explicit, independently selected option. Prototype both a blank description and an established plan that later changes.

### System notes and open questions

- Model stable habit-level text separately from daily journal entries. A generic description string can be sufficient for the first candidate; only introduce structured fields if tasks such as search, display or alternative cues justify them.
- Evaluate whether the field is visible enough in day-to-day usage without overcrowding the list. Editing descriptions should not change completions or implied reminder times.
- Optional absence must round-trip in import/export and synchronization. Existing records need an empty/default interpretation. The context may include private health, relationships or places, so it remains local unless the user chooses the existing backup or future sync mechanism.
- Do we want a free-form reason, structured cue/action fields, both, or a single field with guided suggestions? Does a description belong on the habit row, its detail, or only an edit screen? Does it ever become part of the reminder? Is the user writing personal notes or setting an executable plan?

### Validation

Compare A/B in counterbalanced prototype sessions. Ask users to create one habit from their own life and return after a simulated week, without telling them how to use the description. Assess whether they can set an observable cue/action plan, whether they recall the purpose, time to create and whether clutter makes them abandon creation. Then trial optional guided plans in a two-to-four-week diary study. Measure repeated behavior and perceived automaticity, alongside tracker use and burden. A working field or more frequently filled form is not evidence that the actual habit improved.

## 2. Graduation or marking an acquired habit

### What the literature supports

Habit automaticity is a gradual, individual and context-specific property. In the 2010 daily behavior study, 96 volunteers chose an eating, drinking or activity behavior; 82 had sufficient data for analysis. Estimated time to 95% of the automaticity plateau ranged from 18 to 254 days. These estimates do not establish a universal cutoff or prove that the habit persists after tracking ends. [Lally et al.](https://doi.org/10.1002/ejsp.674).

Buyalskaya et al. used large panel datasets with more than 12 million gym attendance observations and more than 40 million hospital handwashing observations. Their estimated stabilization time differed substantially by behavior, with weeks for handwashing and months for gym attendance. Their operational definition relies on predictability from context, rather than a direct measure of subjective automaticity. [Buyalskaya et al., 2023](https://pubmed.ncbi.nlm.nih.gov/37068252/). A fixed 21/30/66-day graduation threshold would misrepresent this evidence.

Epstein and colleagues surveyed 193 former trackers and interviewed 12 people. Their work on life after self-tracking found that people sometimes continue applying what they learned after ceasing data capture, while others stop for different reasons. This argues for meaningfully supporting the end of tracking rather than treating app abandonment as inherently a product failure. It does not show graduation UI improves persistence. [Epstein et al., 2016, full paper](https://escholarship.org/uc/item/0655n3p4).

Renfree and colleagues' qualitative work on Lift connects reminders and streaks with repetition and potential dependence on the tool. [Renfree et al., 2016](https://doi.org/10.1145/2851581.2892495). The prior Habbits research expands on this evidence, including lapsing and resuming, streak protection, and alternatives to ongoing daily recording. [Prior research](../../../../habbits/docs/research/habit-graduation.md).

### Design and domain options

A habit can no longer be on Today's list because it is acquired, intentionally paused, or unwanted. These have distinct user meanings. Permanent deletion still does exactly what it does in the baseline. The candidate states are hypotheses; keep data intact until product semantics are agreed.

| Option | User-facing behavior | History and reminders | Tradeoff |
|---|---|---|---|
| A: Mark acquired | User chooses “I have acquired this habit”; it moves to an Acquired section | Preserve previous completions, show history through graduation date, suppress reminders and future obligations | Simple, positive exit; the user may silently lapse |
| B: Maintenance | User moves to lower-intensity tracking or periodic reflection while continuing behavior | Preserve prior tracking history, optional new cadence, reduce reminders | Supports gradual handoff, introduces schedule and metric complexity |
| C: Archive/pause | Hide a habit temporarily or indefinitely with a reason; bring it back | History survives and reminders pause | Familiar; fails to distinguish achievement unless reason and language are explicit |
| D: Review prompt | Occasional optional check “Do you still rely on tracking?” | The product can suggest transition but user chooses | Useful moment for reflection; risk of nagging or implied diagnosis |
| E: Automatic graduation at threshold | Cross fixed logged-completion threshold and change state | Would hide the habit without explicit decision | No defensible universal threshold; avoid treating count as proof of automaticity |

Habitify documents a comparable but distinct archive, with retained history and an unarchive action, and a separate whole-account Off Mode. This is evidence that reversible hiding and pausing are used in habit trackers; it is not evidence that an acquired-state transition improves outcomes. [Habitify archive and pause help](https://intercom.help/habitify-app/en/articles/11597864-how-to-pause-or-cut-off-your-habits).

Prefer prototyping A and B. Use language that separates acquiring a habit from recording a completion. A celebratory moment may reinforce the user's choice, but acquisition should not be contingent on a badge or streak. State that it can be tracked again whenever useful.

### Proposed transition semantics for prototype A

Initial state: “Read after breakfast” has 35 completions and the user considers tracking unnecessary. From habit details, choose Mark acquired. Show a short confirmation explaining that the habit leaves Today, future reminders stop, and history remains accessible. Then display an Acquired view with acquisition date and a history summary as of that date. Reactivate from that view; Today displays it again and future reminders may be restored with explicit user choice. Existing logs remain untouched.

Candidate policy for history: calculate streak and completion percentage relative to the last tracked date while displaying the anchor, e.g. “At acquisition, 7-day streak”. Do not continue rolling the values against today, because the period after acquisition is intentionally no longer being measured. Late edits to past records should recompute the displayed summary rather than rewrite the acquisition date; exact boundary day and whether an incomplete graduation day is counted must be discussed alongside the scheduling model.

### State and invariants

- Acquisition is an explicit reversible transition rather than deletion of the habit row; preserving completion history is essential.
- Suppress future notification generation when acquired. Cancel already-scheduled notifications as part of the transition. A delayed notification on another device remains a possibility until delivery coordination is defined.
- Keep acquisition date and historical obligations separate from measurement of automaticity. If reactivated, choose how new scheduled opportunities interact with earlier streaks, completion percentages and historical graduation records. A currently acquired habit need not appear overdue.
- Distinguish pausing from acquiring a habit and the action of completing a daily opportunity. The same completion button must not quietly graduate a habit.
- The prototype's activation behavior is a candidate, not an accepted migration or production state machine.
- A real sync engine would have to reconcile concurrent completion, acquisition, reactivation and deletion. This belongs to Zarya's sync decision, not a widget-level rule. Previously exported backups with no lifecycle field should retain their meaning through a future compatible schema design.

### Validation

Use a qualitative comparison among people with habits they consider established and people who have discontinued tracking before. Give them a scenario of deciding whether to stop measuring a familiar action. Assess comprehension of expected outcome, whether they interpret graduation as a reward or abandonment, whether they can recover history, and whether reactivation feels acceptable. Include people who simply want to stop or suspend a goal.

Then conduct a longer trial of explicit graduation versus maintenance with consenting users who choose to transition. Ask on a weekly basis whether the real activity continues, what cue they rely on, and whether they want to resume tracking. Track outcomes at two, four and eight weeks where feasible. Consider the validated four-item Self-Report Behavioral Automaticity Index (SRBAI) for research assessments of automaticity; it is not an acquisition test or score to impose on the product. [Gardner et al., 2012](https://doi.org/10.1186/1479-5868-9-102). Self-reported behavior is imperfect, but it is more relevant than daily app engagement alone. Avoid interpreting fewer app visits after graduation as failure when that was the person's chosen goal.

Open decisions: naming (“acquired”, “graduated”, “established”), optional reasons, warnings or confirmation, reminders restored or manually enabled, a separate pause, reintegration into Today, historic statistics and schedule semantics.

## 3. Custom notification text

### Current implementation and platform feasibility

Habbits passes the habit name as a notification title, and one localized message (“Time to check in” / “Пора отметиться”) to each scheduled notification. The coordinator resynchronizes when habits, completed days or locale changes and on resume. The service uses the Flutter local notifications plugin and Android inexact scheduling. [Notification service](../../../../habbits/lib/data/services/notification_service.dart), [reminder coordinator](../../../../habbits/lib/ui/core/reminder_coordinator.dart), [domain scheduler](../../../../habbits/lib/domain/reminder_schedule.dart). This suggests a local custom-body field can be passed through the existing pipeline without a backend, but supporting web and multiple devices requires the separate delivery architecture discussion.

Apple encourages concise notification copy and minimizing details exposed in previews, and emphasizes useful direct actions and avoiding unnecessary interruptions. [Apple notification HIG](https://developer.apple.com/design/human-interface-guidelines/notifications), [managing notifications](https://developer.apple.com/design/human-interface-guidelines/managing-notifications). Android supports notification titles and text, expanded presentation, and lock-screen visibility controls; user/OS settings still control actual display. [Android notification overview](https://developer.android.com/develop/ui/views/notifications), [Android build notification](https://developer.android.com/develop/ui/views/notifications/build-notification), [Android lock-screen visibility guidance](https://developer.android.com/design/ui/mobile/guides/home-screen/notifications). A prototype preview can demonstrate expected structure, but cannot predict OEM, locale, font or OS truncation exactly.

### Evidence concerning personalized messages

A microrandomized study tested tailored push messages and their effect on proximal engagement with a health app. The authors report context-dependent effects on app engagement. The results are about a health intervention with system-generated contextual messages, not user-authored habit text, and proximal app opening is distinct from doing the desired behavior. [Bidargaddi et al., 2018](https://www.sciencedirect.com/org/science/article/pii/S2291522218000657).

The electronic Framingham Heart Study factorial randomized experiment compared standard and personalized notifications for study-device use. Personalized messaging varied with participant/device context; its purpose was retention and data collection for a clinical study. [JMIR 2023](https://www.jmir.org/2023/1/e40784). A different randomized patient-portal experiment reported no significant increase in influenza vaccination for messages tailored to demographics and gain/loss or pre-commitment framing. [Personalized influenza vaccination messaging trial, 2021](https://doi.org/10.1007/s11606-021-07023-w). The divergent settings underscore that the effect of personal text should be investigated directly.

Zarya's feature is user-authored notification context rather than an attempt to automatically psychologically tailor messages. It can express purpose, make instructions concrete, or add warmth. More persuasive or frequent notifications should not automatically be a goal; notifications are an interruption users control.

### Candidate UI

A. Keep the existing reminder time setting and add optional “Notification text”. Empty text uses the current localized body. With the habit title “Read”, custom body “Two pages after coffee. One idea is enough.”, preview the title and body, then save. “Use default” clears the override.

B. Add “Private notification” or “Show habit in notifications” alongside the text. In a private mode, use a generic title and body rather than exposing sensitive habit names. A preview shows the exact outgoing payload in that mode. Make clear that lock-screen preview settings are controlled by the OS.

An optional test-only preview of expanded versus compact presentation helps choose length and contextual detail. The user must be able to edit or disable text without changing schedule times. A description field is not implicitly copied into notification text because it may contain private information.

### Implementation implications and edge cases

- Model custom text as an optional user-authored string distinct from localization keys. Empty or whitespace-only falls back to default. Avoid automatically translating user text after a locale switch.
- Preserve explicit custom text across edit, resync, import/export and sync. Legacy backups without a text field default to localized copy. An edit must reschedule previously queued notifications using the current canonical values.
- Bound length and trim if agreed; a hard length limit should support both Cyrillic and emoji. A character count is not a promise of visible lock-screen lines. Test very long descriptions, line breaks, emoji, text size and notification privacy.
- No reminder means no scheduled notification regardless of stored text. Clarify whether re-enabling the reminder restores the saved custom text. Default permission-denied and notification budget warnings continue to be relevant.
- Time and recurrence must remain separate from content selection. Privacy settings may be per habit, per device or global; decide explicitly before cloud sync.

### Validation

In a usability session, ask participants to set a reminder for a neutral and a potentially sensitive habit; inspect whether they understand what could appear on the lock screen. Test saving, clearing, editing, toggling off/on and changing app locale. In a short within-person trial compare default copy and user's own copy, holding timing fixed. Ask whether it prompted the intended real-world action, whether it felt supportive, whether it was ignored or intrusive, and whether users subsequently turn reminders off. Notification opening alone is insufficient to evaluate this.

Open decisions: title customization versus body only, function of privacy controls, limits, retention after disabling, reminder template affordances, conditional actions, and whether notification settings should synchronize or stay device-specific.

## 4. UX and design improvement

### Baseline and comparison

Habbits already distinguishes entry, daily checking, recent history and full detail in its interactive map. The baseline offers a quick daily action, a visual streak, 7-day context in a row, and a detail view. [Habbits story map](../prototypes/habbits-story-map.html). A new Zarya Today screen needs to unify habits and tasks while preserving their distinct semantics. The UX problem is whether people can immediately identify today's obligations, act quickly, and understand their progress and state—rather than whether the dashboard is more visually elaborate.

First-party product patterns provide design hypotheses:

- [Streaks](https://streaks.app/) presents a compact habit overview, flexible repetition, reminders when tasks remain undone, widgets and wearable interaction. Its [store listing](https://apps.apple.com/us/app/streaks/id963034692) also advertises icons and visual themes, statistics and notes. This demonstrates that fast interaction and deeper history can coexist across views.
- [Loop Habit Tracker](https://github.com/iSoron/uhabits/blob/dev/README.md) is a useful offline analog: its public documentation describes flexible schedules, history and reminders with direct action controls. This is especially relevant to a local-first design. Its implementations and vocabulary are its own and should not be mechanically transplanted.
- The earlier Habbits graduation comparison includes paused and skipped behavior across other vendors, with links and limitations. [Existing competitive research](../../../../habbits/docs/research/habit-graduation.md). Treat vendor feature descriptions as evidence of existence only. Presence and popularity do not establish what is usable or motivating for our target audience.

### Candidate experience A: action-first Today

A time- or schedule-aware daily list prioritizes what is due and supports a single clear completion action. Show category, icon or short cue only when it contributes to the distinction between items. Completed habits show a persistent checked state and can be reopened or undone intentionally. Place progress summaries and history behind details (or a small secondary visual cue). This is particularly suitable when tasks coexist in one view.

Example fixture: Read (due), Morning walk (completed), Stretch (off-day), and a task. On the due habit the user can check it, undo, open details, or see explanatory why/when information. Off-day and acquired items must not look like failures or today’s obligations.

### Candidate experience B: compact habit cards

Use a recognizable visual grouping with color/icon, habit name, completion control and a concise 7-day or scheduled-progress indicator. Action remains direct; detail provides richer statistics, history, descriptions, editable rules and awards. A card-level history strip supports scanning but can become dense when users have many habits or large fonts. It may make task/habit integration harder if cards are too different in weight.

### Candidate experience C: progressive detail

Use list/card views depending on information intent or offer a user-selected density. Show only current obligation and completion in Today, with analytical cards in a separate Habits view. Avoid premature theme variants before testing the actual workflow. If a separate Habits tab is necessary to support reflection and management, check users can navigate back to Today without losing context.

The prototypes can expose alternative overview modes as reviewer controls outside the app surface. Both should use the same fixture, preserve the same habit state and support genuine check, undo and navigation to detail. Opening a full-screen celebration or giving points is a separate achievement hypothesis addressed in its own report.

### Accessibility and interaction criteria

Use [WCAG 2.2](https://www.w3.org/TR/WCAG22/) as the web baseline. For ordinary text, minimum AA contrast ratio is 4.5:1 and large text 3:1. Applicable visual indicators of components/state should meet non-text contrast requirements; color alone cannot encode checked, missed or unavailable state. Pointer targets generally meet 24×24 CSS px minimum with documented exceptions in 2.5.8; 44×44 is the enhanced criterion and a reasonable prototype target. Provide a non-drag alternative when dragging performs a reorder, according to 2.5.7. For native accessibility follow platform guidance at the operating size, including [Apple accessibility HIG](https://developer.apple.com/design/human-interface-guidelines/accessibility) and [Flutter accessibility design and styling](https://docs.flutter.dev/ui/accessibility/ui-design-and-styling). On mobile make controls comfortably tappable (44pt iOS / 48dp Android conventions), focusable, named, and operable without color discrimination.

Use visual text, shape and accessible state together: “Read, due today, unchecked”; “Walk, complete”. Feedback for state changes should be perceivable without motion, sound or vibration alone. Support dynamic text size without clipping, keyboard focus navigation, screen-reader announcements of relevant state changes, and reduced-motion preferences. An animation must not slow the actual interaction or prevent immediate undo. A decorative effect is dispensable when accessibility preferences disable it. Review [WCAG animation from interactions criterion 2.3.3](https://www.w3.org/TR/WCAG22/#animation-from-interactions).

### Validation plan

| Task | Comparative evidence |
|---|---|
| Identify what is due today in a mixed task/habit list | Time, first click, missed/incorrect items and state misunderstandings |
| Check and undo a habit | Successful action, action count, accidental navigation, confidence |
| Understand a non-due or missed habit | Correct explanation of distinction without coaching |
| Find context or edit schedule from Today | Navigation success and time; return without losing state |
| Read progress over a week | Correct interpretation of denominators, skipped/off-days and streak |
| Manage ten or more habits | Scroll burden, discoverability, density preference |
| Large text / screen reader / keyboard / reduced motion | Completion without visual-only cues; controls remain reachable; feedback perceived |

Run counterbalanced tests of A and B with the same starting data and tasks, mobile narrow and wide layouts. Start with a small formative sample to detect severe issues, then validate with a larger representative sample if estimating differences. Record participant goals and accessibility context; a five-person qualitative round is a way to discover problems rather than a representative effect estimate. Use neutral prompts and do not show reviewer hints or expected outcomes during participant tests. If the combined Today view proves easy to use, test repeat usage and subjective burden over multiple weeks. Measure ease of doing the actual habit, not just clicks or app opens.

### Open design decisions

- Primary daily surface and distinction between tasks, due habits and flexible-quota habits.
- Row density, progress placement, access to descriptions, and completion feedback timing.
- Categories/groups, sorting and ordering rules when tasks and habits coexist.
- Which details are essential on Today versus history or habit detail.
- A high-contrast palette with readable state labels, dark mode and text scaling.
- Whether achievements and graduation appear on an everyday view or are opt-in reflection/review.

## Proposal traceability and evaluation sequence

These are discovery alternatives and should receive explicit Proposed / Unverified behavior badges. Statements about the existing implementation can be marked Existing / Supported with source references. Research supports plausible mechanisms and practical constraints; it does not support a blanket “validated” badge for proposed Zarya interactions.

1. First compare descriptions and control density using shared fixtures in the existing story map.
2. Compare graduation with maintenance and ensure that users understand retained history and the ability to resume.
3. Test custom reminder preview, default restoration and privacy.
4. Run integrated Today scenarios using schedule policy candidates and achievement feedback from the related research streams; avoid changing all features at once when evaluating individual effects.
5. Turn findings into decisions only when the intended user outcome and a feasible behavior policy have been established. Record unresolved product questions and what they block.

The success criteria for an actual implementation, such as preserving history, emitting correct custom or localized reminder text and accessibility, differ from evidence that the feature improves users' lives. Both are needed before calling a proposal established.
