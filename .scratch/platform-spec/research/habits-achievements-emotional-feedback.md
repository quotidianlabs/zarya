# Habit achievements and emotional feedback

**Discovery question:** How might Zarya recognize progress in a way that feels personally meaningful and encourages a sustainable habit? This is a proposed product direction. Habbits' current check-off, history, completion percentage and streak are the baseline.

**Recommendation for experiments:** Start with informational, optional celebration of a real milestone, a small collection of transparent achievements, and recognition of returning after a lapse. Compare these with the quiet existing check-off. Keep reward systems subordinate to the user's own reason for the habit. Retain the ability to turn off nonessential animations and keep correction possible. The evidence supports investigating the direction; it does not validate any particular animation, achievement threshold or expected engagement lift in Zarya.

## 1. What outcomes matter?

| Outcome | Why measure it |
|---|---|
| Acknowledgment | The user understands a completion saved and sees the significance of the action. |
| Emotional response | The user experiences satisfaction or encouragement rather than guilt, infantilization, or visual distraction. |
| Real behavior | People repeat a desired action in their own context. More entries alone can be reporting behavior. |
| Resilience | A missed day, schedule change or break remains compatible with returning to the habit. |
| Independence | A person may decide that a habit has become sufficiently stable to stop tracking it. App retention alone would misclassify that success. |

The most informative evaluation compares emotional value and real behavior with the baseline, rather than evaluating an attractive celebration in isolation. High engagement with an achievement catalog might be evidence of an engaging catalog alone.

Habbits currently calculates a current streak of successive calendar dates and a percentage from first completion, with a rolling maximum of 30 days. It allows historical edits. See [streak.dart](../../../../habbits/lib/domain/streak.dart) and [completion_stats.dart](../../../../habbits/lib/domain/completion_stats.dart). An award must use schedule-aware facts if Zarya supports days off or flexible weekly goals. Existing daily-only statistics are therefore inputs to the design, rather than future award requirements.

## 2. Research evidence

The following sources are original research papers, systematic quantitative reviews or standards. Results describe their own populations and measures; transfer to a general-purpose, local-first habit tracker is untested.

| Source | Finding | Implication and boundary |
|---|---|---|
| Deci, Koestner & Ryan (1999), [Psychological Bulletin](https://pubmed.ncbi.nlm.nih.gov/10589297/) | Meta-analysis of 128 experiments. Positive feedback enhanced free-choice behavior (d = 0.33) and reported interest (d = 0.31). Expected tangible contingent rewards often decreased intrinsic motivation. | Recognition may be useful when informative; pressure or a reward that becomes the reason for acting is worth testing for. These varied experimental tasks do not establish that a virtual badge is harmful or helpful. |
| Silverman & Barasch (2023), [Journal of Consumer Research](https://academic.oup.com/jcr/article/49/6/1095/6623414) | Across seven studies, displayed uninterrupted streaks affected subsequent choices relative to broken streaks even with identical underlying activity. Self-blame magnified the effect; an opportunity for repair reduced it. | A streak can become a goal in its own right. Show truthful history, recognize returning, and make data correction easy. A missed performance and a missed log should not be conflated. The repair finding supports testing flexibility; it does not establish a purchasable freeze or retroactive credit rule. |
| Stawarz, Cox & Blandford (2015), [CHI / author institutional repository](https://discovery.ucl.ac.uk/id/eprint/1468224/) | In a four-week study alongside a review of 115 apps, reminders supported repetition but hindered automaticity compared with event-based contextual cues. Positive reinforcement did not help habit formation in that experiment. | Design reward experiments around the behavior, context and personal cue. A reward for tapping check-off cannot prove stronger automaticity. |
| Sailer et al. (2017), [Computers in Human Behavior](https://doi.org/10.1016/j.chb.2016.12.033) | A randomized online simulation compared bundles of game design elements. Badges, leaderboards and performance graphs were associated with competence and perceived meaningfulness, whereas avatars, narratives and teammates addressed relatedness. | Make the intended psychological mechanism explicit. Private milestones and visible progress may suit a competence-oriented tracker. Avatar or social features are different hypotheses. Because elements were grouped in the experiment, it does not isolate a badge effect. |
| Patel et al. (2019), [STEP UP randomized clinical trial](https://pmc.ncbi.nlm.nih.gov/articles/PMC6735420/) | 602 US adults with BMI at least 25, 24-week intervention and 12-week follow-up. Points, levels and social incentives increased wearable-measured steps during intervention, with competition most effective in that population. Step increases across game arms were approximately 600–900 per day during intervention. | Gamification is capable of changing objectively measured behavior in a structured program. This result cannot predict a private badge effect: participants had wearables, a chosen step target, daily feedback and social incentives. |
| Patel et al. (2021), [randomized trial in adults with uncontrolled diabetes](https://pmc.ncbi.nlm.nih.gov/articles/PMC8144928/) | 361 participants, one year. Support and competition game arms increased steps versus control, collaboration was not statistically distinguishable. Between-group weight and glycemic results did not show a significant advantage. | Even a successful intervention on a behavior measure need not improve the downstream outcome. There is no basis to claim clinical benefits for a habit-tracker reward design. |
| 2025 systematic review, [digital health apps with versus without gamification](https://pubmed.ncbi.nlm.nih.gov/39764571/) | 36 randomized trials, 49 trial comparisons, 10,079 participants. The gamification versions produced a mean difference of 489 steps/day (95% CI 64–914, high certainty), interpreted by the authors as trivial; several adiposity measures showed slight improvements. | Average effects in this field are modest. It is not evidence that more game mechanics produce larger or more durable effects. Most trials addressed physical activity or weight, not general habit tracking. |
| Lally et al. (2010), [How are habits formed?](https://doi.org/10.1002/ejsp.674) | Habit automaticity increased with repeated contextual behavior along an asymptotic curve, with substantial individual variation. One missed opportunity did not materially alter the studied habit formation process. | Cumulative achievements can commemorate repetition without assigning a universal mastery threshold. One missed check-off is a poor reason to declare past practice worthless. |
| Buyalskaya et al. (2023), [What can machine learning tell us about habit formation?](https://doi.org/10.1073/pnas.2216115120) | Objective data from exercise and hospital handwashing demonstrated different habit formation times by activity and context. | A badge at 21, 30, 66 or 100 days cannot certify automaticity. If graduation is represented, let the user judge their own stability. |
| Epstein et al. (2016), [Beyond Abandonment to Next Steps](https://doi.org/10.1145/2858036.2858045) | Research distinguishes reasons for ceasing personal tracking, including learning enough, burdens and changes to goals. | Reward an intentional end to tracking if the user finds that useful. Preserve history and permit return. More logging is not the sole success metric. |

The earlier [Habbits graduation research](../../../../habbits/docs/research/habit-graduation.md) has useful context on habit automaticity, logging burden, skips and pauses. Its findings also motivate a graceful recovery experience. The study designs and domain evidence above add gamification and emotional-feedback dimensions to that work.

### Interpretation

The strongest relevant findings favor testing descriptive progress feedback against a minimal baseline. Long streaks can motivate but make the displayed record psychologically consequential. A one-shot animation paired with accurate feedback is cheaper to experiment with than an economy or mascot. No cited source establishes an optimal confetti duration, award schedule, badge count, personalization system or Zarya-specific effect. Emotional design also depends on audience preferences; an adult who wants a calm tool may find the same animation charming, intrusive, or patronizing.

## 3. Product patterns

These first-party descriptions establish that the products offer particular behaviors; they do not establish efficacy, preference or market demand.

| Product | Observed pattern | Transfer question |
|---|---|---|
| [Duolingo: milestone animation](https://blog.duolingo.com/streak-milestone-design-animation/) | The product designed emphatic celebration of consecutive-study landmarks and iterated mascot animations; the team notes cultural differences in fire metaphors. | How much visual expression feels appropriate in Zarya? A product-specific visual vocabulary can emerge without inheriting Duolingo characters or flame design. |
| [Duolingo: streak help](https://www.duolingo.com/help/what-is-a-streak) | Daily lesson streak and a freeze mechanism. | Whether breaks should be neutral and explicit. Avoid importing its gems, virtual purchases and learning-session definition by default. |
| [Apple Fitness: activity goals](https://support.apple.com/en-ie/guide/iphone/iph9a08e004e/27/ios/27) | Ring goals can vary and a user can pause Activity rings for up to 90 days without breaking award streaks. | Rest can be an intentional, visible schedule decision. A tracker should distinguish pause from completion. |
| [Habitica features](https://habitica.com/static/features) and [FAQ](https://habitica.com/static/faq) | Tasks provide gold, experience and items; a full RPG includes levels, parties and punishment for certain missed obligations. | Such a system is a substantially larger product choice. The consequences of penalties and economies need independent validation and do not follow from adding a badge. |
| [Finch](https://finchcare.com/about-finch) | Users earn energy from self-care steps, send a pet on adventures and customize its home or appearance. | Companion-based emotional engagement is plausible but introduces character/content maintenance and a different motivational mechanism. Research as a separate concept if the user requests it. |

## 4. Candidate mechanisms

### A. Immediate acknowledgment

Completion interaction returns a filled checkmark, a concise descriptive message and an accessible state update. Undo is kept available. Variants:

- **Quiet:** immediate state transition and static acknowledgement.
- **Expressive:** a short, one-shot checkmark flourish or expanding ring alongside the same acknowledgement.
- **Reduced motion:** equivalent static end state and text, where system preference or a user setting disables motion.

**Hypothesis:** expressive feedback gives the action a satisfying finish and improves clarity or positive emotion without slowing repeated logging. It may deliver no incremental value or may frustrate fast, frequent users.

Do not force a modal after every check-in. Keep the next habit actionable. For accessibility, do not depend on animation, sound or color as the only evidence of completion.

### B. Durable milestone collection

A small, explorable set of achievements can make progress legible and create occasional opportunities for celebration. Candidate catalog, all provisional thresholds:

| Achievement | Proposed condition | Expected meaning |
|---|---|---|
| First step | First recorded completion | Beginning a routine |
| Ten check-offs | Ten distinct qualifying habit completions | Cumulative practice |
| Consistent week | Complete all scheduled opportunities in a closed week, or achieve a defined weekly quota | Meeting a chosen plan |
| Personal best | Exceed prior computed qualifying streak | Improvement compared with oneself |
| Welcome back | Record a completion after one or more eligible missed opportunities | Resuming practice |
| Graduated | Explicit user decision to stop active tracking while retaining history | Recognition of a self-assessed transition |

A catalog should reveal the exact qualifying rule and current progress. Thresholds are product ideas, not empirical measures of learning or automaticity. Cumulative achievements remain independent of current streak, and a missed day does not undo prior recorded activity. A weekly goal must distinguish an open period, a successful closed period and a neutral period with no required opportunities. Some badges may be redundant with existing statistics; evaluate a compact section versus a dedicated collection.

### C. Comeback and recovery

A strict streak display communicates an exact uninterrupted run. Compare an otherwise identical return screen with additional compassionate recognition of renewed practice, e.g. “Welcome back. You’ve logged 10 times so far.” Do not imply that a skipped or missed scheduled day becomes a completion. Separate backfill (correcting a record), plan skip (neutral by agreed schedule semantics), and lapse (a missed eligible opportunity). A return milestone can acknowledge a new logged completion following a lapse; decide what counts when the lapse is merely an absent self-report.

### D. Deferred alternatives: economy or companion

A customizable reward currency/character could make a whole product identity engaging, but entails content production, repeated reward decisions, currencies and possibly pressure to open the app. A loss economy introduces negative consequences for missed real-life obligations and might foster dishonest logging. A social leaderboard introduces cross-user comparison, privacy and backend costs, and is outside the present personal-local-first scope unless requirements change. These ideas should remain distinct opportunities rather than dependencies of milestone feedback.

## 5. Rules and unresolved design decisions

Separate a habit's history, derived milestone eligibility, and a display event. An example definition might be the tuple (habit ID, achievement-rule ID, rule version, qualifying period or threshold). A stable key provides a way to avoid accidental duplicates after rerender, sync, retry or undo. Current Habbits completions are boolean per day; count only qualifying, distinct recorded dates for the provisional ten-check-offs milestone.

| Starting state | User action or event | Proposed observable state |
|---|---|---|
| Nine qualifying completions | Check off the tenth | History has ten; milestone becomes eligible and may celebrate once. |
| Tenth completion exists | Undo tenth check-off | History returns to nine; a derived eligibility display shows nine. Avoid an accusatory award-loss message. |
| Completion was undone | Recheck the same date | Eligibility returns to ten; repeated visual celebration from toggling is suppressed. |
| Existing habit has ten or more historical records | Initial sync/import or opening app | Collection can indicate eligible milestones without replaying a burst of past celebrations. |
| Duplicate completion arrives from another device | Sync repeats event | History and derived milestone remain the same. |
| Scheduled Monday, Wednesday, Friday | Tuesday left unchecked | Tuesday contributes neither a missed opportunity nor an achievement toward consistency. |
| User returns after missed scheduled date(s) | Records a new completion | Consistency streak and cumulative achievements remain separate. A return acknowledgement may appear. |
| Reduced motion enabled | Trigger achievement | Same awarded facts shown immediately without movement. |

Two competing policies need deliberate selection for correction:

- **Derived achievement:** Show the milestone only while its condition is satisfied by actual records. A corrected history can remove eligibility, with an unobtrusive explanation on detail. Lower sync complexity.
- **Historical achievement:** Persist an awarded event with timestamp and rule version even after history correction, clearly distinguishing earned at the time from current statistics. This adds persistence, migration, deletion and conflict semantics.

For a prototype, use derived eligibility and a session-scoped celebration ledger. In a real local-first system, decide how a synchronized ledger represents delivery preference versus achievement fact across devices; replay should be neither noisy nor a source of multiple rewards. An event earned on one device could appear silently elsewhere. Do not equate imported history with new user action. A recurring-week achievement depends on scheduling specification, including time zone, edited schedules and exceptions.

Other questions:

1. Are awards per habit, per user or both? Global aggregation across unlike tasks and schedules risks rewarding creation of trivial habits.
2. Should collection be optional, hidden by default, or prominent? Is the name “Achievements” adult enough for intended users?
3. Is personal-best streak defined by eligible opportunity count, calendar time or qualified periods, and how is it recomputed after a schedule edit?
4. Which events warrant celebration rather than the standard acknowledgment? What if the user completes five habits rapidly?
5. Do habit graduation and recovery have their own distinct milestone, or does that trivialize the user's self-assessment?
6. Should settings separate animation, haptic and achievement visibility, or use one feedback intensity choice?
7. How do we convey corrected eligibility without shame and avoid implying that a user has failed when the underlying action actually happened?
8. When a habit is deleted, what remains in an achievement collection or backup? Decide with the data model.
9. What is required to keep identity private on shared displays or notifications if an award names a habit?

## 6. Accessibility and presentation

[WCAG 2.3.3 Animation from Interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html) is Level AAA guidance to make nonessential interaction motion disableable. [WCAG 2.3.1 Three Flashes or Below Threshold](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html) covers flashing, and [WCAG 4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) covers conveying status through assistive technology without requiring focus movement. These provide concrete constraints for the browser prototype and useful design guidance across platforms.

Respect system reduced motion, offer a manual choice if appropriate, preserve the static result, and avoid moving focus when a passive celebration appears. Disable flashing and repetitive movement. Keep animation bounded, nonlooping and interruptible. The exact style and timing are design variables. Do not use proprietary visual assets from the compared products. Consider haptic feedback optional and simulator-specific; web prototypes cannot establish native haptic experience. An achievement icon should have text, a readable label and sufficient contrast, and a missed status should not rely on red alone.

## 7. Validation plan

### Stage one: formative comparison

Recruit users who actually track or are trying to form habits; include people who stopped tracking, people with strict daily or flexible schedules, and users who prefer less motion. A small initial set of usability sessions can identify problems; does not establish statistical effect. Counterbalance prototype order and use identical scenario fixtures.

- Ask participants to complete a normal habit, correct a mistaken completion, reach a milestone and return after a gap.
- Compare quiet versus expressive acknowledgment and cumulative versus streak-centric achievements.
- Observe completion time, ability to continue without interruption, comprehension of badge condition and whether people mistake log count for behavior or automaticity.
- Ask participants to describe emotional response in their own terms before showing design labels. Capture whether feedback feels encouraging, pressured, distracting, or patronizing, and when they would disable it.
- Ask a reduced-motion participant to perform equivalent actions with the animation disabled; check keyboard and screen-reader status.
- Check whether a planned break and an actual miss are understood.

Define success before the sessions: the next action remains obvious and accessible; history does not change accidentally; participants understand the badge rule and can correct the record; expressive feedback creates a meaningful preference for some users without substantial interruption or pressure. Record trade-offs and objections, including differing user preferences.

### Stage two: longitudinal trial

An optional 4–8 week experiment could compare minimal acknowledgment with a compact milestone package; the length is a planning hypothesis, not a validated duration. Use opt-in recruitment and avoid collecting private logs by default. Track the user's own reported target behavior where practical, eligible opportunities completed, recovery after a missed opportunity, disabling feedback, and voluntary continuation without prompts. Ask about perceived autonomy, personal meaning, guilt or pressure and whether tracking has become unnecessary. Compare results with baseline and avoid causal claims from uncontrolled self-report. A powered randomized comparison would need a sample-size calculation for defined outcome and effect size; formative results are not a substitute.

### Suggested story-map entries

| Proposed story | Evidence status and open experiment |
|---|---|
| Feel a completion recognized | Positive feedback and interaction accessibility have supporting research. The Zarya animation itself is unverified. Compare quiet and expressive variants; validate interruption and preference. |
| Unlock a cumulative achievement | Competence feedback and gamification have indirect support. Exact threshold, badge concept and impact are unverified. Try nine-to-ten, undo/recheck and initial import. |
| Return after a lapse | Streak-framing evidence is direct for logged patterns in other domains. Validate plain restart versus cumulative comeback message. |
| Review and control celebrations | WCAG supports disableable nonessential motion. Whether a dedicated collection or intensity setting is wanted remains unverified. |

Link these proposals to baseline H03/H04 (check off and undo), H05/H07 (review and streak) and H15/H16 (preferences) of the [Habbits story map](../prototypes/habbits-story-map.html). Keep the existing behavior visible in the baseline rather than silently changing it.

**Decision at this stage:** no production award mechanism selected. Research supports comparing low-cost alternatives first, with real user feedback, schedule-aware semantics and accessibility verified before specifying delivery.
