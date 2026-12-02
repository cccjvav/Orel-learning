# Teaching handover — OReL self-study

Last updated: 2026-09-18. Read this before continuing instruction.

## Mission and learner preferences

The user wants a patient lecturer/teacher throughout the actual course materials, not a summary generator, a new app, or assignment-heavy tutoring. Assume little prior familiarity with terminology. Use simple language without sacrificing accuracy. Explain the reason for each step, demonstrate worked examples, then offer short supported practice. Introduce mathematics gradually. The user learns by seeing how to do things.

Keep chat lessons manageable: one conceptual advance at a time, usually one low-pressure checkpoint. Give specific feedback on their reasoning; refine imprecise claims kindly. Do not interpret agreement such as “yes” as demonstrated mastery.

The user explicitly requires permanent lesson documentation and regular Git pushes. Save useful chat explanations and learning observations, not only summaries. Push at meaningful checkpoints. The user requested this handover so a future assistant can continue without restarting.

## Repository and sources

- Repository: `cccjvav/Orel-learning`.
- This session's fixed working branch: `arena/01a0b3fa-orel-learning`. Do not switch branches or push another branch.
- Materials were found on `origin/main` after fetching. They are now copied into `OReL Material/OReL Material/`. Do not ask the user to upload them again.
- The duplicate ZIP was intentionally not copied. The PDFs match their source blobs.
- `coues_material.html` is the supplied schedule. The introduction PDF has a tentative schedule differing in places. Use the roadmap as a self-study sequence, not a claim about exact lecture chronology.
- Source references use 1-based PDF page numbers; printed slide numbers differ because of overlays.
- Earlier branch `arena/01a0b1ce-orel-learning`, reviewed at `6b76729b54c6d409232b680b7af8e9c6b43a0d36`, contains a static demo learning app about programming variables. Useful teaching principles were reused, but its subject, fictional progress, and learner details must NOT be mistaken for this user's course or progress. No need to build/import the app.

## Files to read

1. `lessons/README.md`: lesson index and current position.
2. `lessons/TEACHING-GUIDE.md`: teaching/documentation conventions.
3. `lessons/COURSE-MAP.md`: planned topic coverage and source inventory.
4. `lessons/01-learning-by-making-decisions.md`: first lesson plus actual follow-up discussion.
5. `lessons/02-expected-reward.md`: next short lesson and continuation point.

Keep this file and the index current as teaching advances. Distinguish written material, material introduced in chat, and understanding actually demonstrated.

## What the learner has demonstrated

Through their own answers, the learner has recognized:

- Always returning to the first good café may prevent discovering a better option.
- Repeated visits help investigate variation and estimate average quality.
- Adding a rating of 10 to an existing average of 7 raises the average, because 10 exceeds 7.
- Mostly choosing the currently promising café while sometimes trying another balances benefiting now with discovery.

Their wording about finding the “true average” was refined: finite observations estimate it, rather than generally identify it exactly. Their description of quality becoming “more constant” was refined: more data improves knowledge of the mean, not necessarily the consistency of individual coffees. These refinements were explained, but not independently checked.

## Examples already used

- B's ratings: 4, 8, 7, 9, 7. Sum 35, sample average 7.
- Add a rating of 10: sum 45 over six visits, average 7.5.
- Do NOT average 7 and 10 equally: the old average represents five visits.
- Incremental update: old average + (new rating − old average) / new count.
- A averaging 7 over 100 visits versus B averaging 6 over two visits: better estimate versus uncertainty. Assumptions about comparable variation and stable independent sampling matter.
- Epsilon-greedy introduced as a supplementary intuitive example: 90% select current best estimated café; 10% choose uniformly between both cafés. While A's estimate is higher, B is selected 5% of the time, not 10%. Exploration can select A; probabilities are not exact schedules. Exploitation switches to B if its estimate becomes higher. No mastery of this calculation was tested.

## Current teaching point and immediate next step

The user said “Yes, you can continue now” and requested this handover. Lesson 02 introduces expected reward using a known toy model:

- B gives reward 10 with probability 0.25 and reward 6 with probability 0.75.
- Expected reward = 10 × 0.25 + 6 × 0.75 = 7.
- This is a probability-weighted average, not a promised next outcome.
- B never produces a 7 in that model; an expected value need not be an attainable individual outcome.
- Real bandit learners do not know the underlying probabilities; they estimate means from observations.

The learner correctly answered that expectation is an average and need not equal an individual outcome. They then asked what “bandit problem” means. We clarified the name, arms/options, repeated choices, chosen-action-only feedback, and total-reward objective using the café example (saved in Lesson 02). Next, ensure this terminology is comfortable before introducing symbols and loss notation. Their conceptual expectation answer is demonstrated; independent probability calculations have not been checked.

## Topics NOT yet demonstrated

Regret, MDPs, policies, and planning appear in the written first lesson, but have not been substantively checked in chat. Probability/expected reward is only now being introduced. No confidence bounds, UCB/LCB proof, adversarial algorithms, or RL algorithms have been taught. Do not jump to them as if prerequisites are mastered.

Avoid conflating sample average with true mean, variability with uncertainty, or realized regret relative to the best fixed action in hindsight with pseudo-regret relative to the best true mean. Fixed-rate epsilon-greedy is illustrative, not an optimal method or the exact method presented in the course's bandit slides.

## Source coverage and practical caveats

Introductory PDFs read closely: `Course Introduction - OReL2026.pdf`, `Online Machine Learning.pdf`, and introductory material in `Online Learning Setup and Stochastic Bandits.pdf`. Remaining PDFs are inventoried, not all read or verified.

PDF text was extracted with `pypdf` in a local virtual environment; `.cache/` and `.venv/` are ignored and may need recreation. Check equations against the PDFs if extracted text is garbled.

The course introduction (PDF p. 18) prohibits LLM use for submitted home assignments. We are providing self-study teaching and original training examples, not submission-ready course homework.

The user enabled Google Docs, but has not requested moving lessons there. No Google Docs document has been created. Repository Markdown is the established documentation location.

## Git continuity

Use `git status`, fetch the session branch, and inspect local/remote history before committing. In this environment, later turns have sometimes shown the initial local commit despite retaining files from earlier pushed work. Do not force-push or discard content to repair that. Compare files/history and preserve both existing work and remote commits before integrating. A rejected push is not a successful push.

Previous remote checkpoint before this handover: `e633d3b`, containing the epsilon-greedy discussion. This handover and Lesson 02 are intended to be committed and pushed together; use Git history to verify the resulting commit rather than relying on a stale hash in this document.


### Latest continuation checkpoint

After the bandit explanation, the user replied “ok.” We proceeded to introduce `R` as a random reward and `𝔼[R]` as its expected value, using the existing 10/6 probability example. Agreement is not evidence of mastery of bandits or notation. The next question asks the learner to calculate **0.5 × 8 + 0.5 × 4** for a new café; no answer has been received. Respond to that calculation next, then proceed gradually toward loss notation and regret. Do not restart the earlier expectation checkpoint.

### Latest learner answer and next teaching point

The learner correctly answered **6** for the supported calculation `0.5 × 8 + 0.5 × 4`. That checkpoint is complete. We now illustrate averaging over choices: given true means A = 7 and B = 6, a direct 90% A / 10% B rule earns expected reward 6.9 per visit, an expected shortfall of 0.1 compared with always A. Explicitly distinguish this rule from the earlier epsilon-greedy example (95% A / 5% B). The next conceptual question asks why a learner might still sometimes try B when its mean is not known in advance. Do not assume the new calculation or the distinction between regret benchmarks has been mastered.

### Latest checkpoint: exploration motivation confirmed; loss notation next

The learner correctly answered that we explore B because we do not yet know enough about it. The next explanation bridges rewards to the course's losses: divide 0–10 coffee ratings by 10, then set loss = 1 − normalized reward. Examples: rating 7 gives reward 0.7 and loss 0.3; rating 2 gives loss 0.8. Pending question: rating 8 gives reward 0.8—what is the loss, and is it preferable to the loss from rating 7? Answer not yet received. Next, once this direction is comfortable, introduce a small loss-based regret example with a best-fixed-action benchmark. Do not restart previous completed checkpoints.

### Latest continuation: Lesson 03, regret

The learner correctly answered the reward-to-loss checkpoint: 1 − 0.8 = 0.2, better than 0.3 because lower is preferable. Introduced Lesson 03 (`lessons/03-regret.md`) with a three-round realized-loss table. A losses = [0.2, 0.6, 0.1]; B losses = [0.4, 0.3, 0.2]. Both fixed choices total 0.9. Our choices A,A,B total 1.0, giving regret 0.1. Explain “fixed” and “in hindsight,” and that the full table is for evaluation, not bandit feedback available to the learner.

Pending checkpoint: change our choices to A,B,B, total loss 0.7. Ask for 0.7 − 0.9. Correct result is −0.2; use it to explain that realized regret against a fixed comparator can be negative because a switching learner can beat both fixed choices. No answer received yet. Do not confuse this with nonnegative stochastic pseudo-regret.

### Latest answer: negative regret calculated correctly

The learner correctly answered **−0.2** for the regret checkpoint. The follow-up explains that our switching sequence A,B,B incurs 0.2 less loss than the best fixed café. This does not mean our sequence is the best possible: A,B,A totals 0.6 instead of 0.7. Explain the signs of regret and preserve the fixed comparator. Next pending question: would always choosing A produce negative regret in this same table? Expected answer: no, total 0.9 minus best-fixed total 0.9 is zero. Calculation of −0.2 is demonstrated; interpretation is introduced but not yet checked.

### Latest continuation: average regret

The learner correctly answered **zero** for always-A's 0.9 total minus the 0.9 benchmark. Next introduced total versus average regret, tied to the sublinear-regret goal on PDF p. 5 of the bandit setup slides. Illustrative totals: 10 over 100 rounds -> 0.10 per round; 20 over 1,000 -> 0.02. Increasing total regret can coexist with decreasing average gap. These are illustrations, not measured results or proof of an asymptotic guarantee. Pending supported calculation: total regret 30 over 1,000 rounds; what is 30 / 1,000? Correct result 0.03, not yet answered. Introduce formal sublinear notation only gradually, and avoid claiming realized regret must be nonnegative or monotone.

### Latest continuation: concrete sublinear growth

The learner correctly calculated **0.03** for 30 / 1,000. We now contrast illustrative total-regret growth √T versus 0.1T, using T = 100, 10,000, 1,000,000. Square-root totals 10, 100, 1,000 yield average gaps 0.1, 0.01, 0.001; linear totals keep average gap at 0.1. These are illustrative growth patterns, not measured café results or a proven bound for an algorithm. Explain the square root and T before relying on symbols. R_T in this section means regret; earlier R meant reward, so explicitly distinguish them. Pending conceptual question: which pattern makes average regret approach zero, and why? The arithmetic is demonstrated; the sublinear-growth interpretation is not yet independently checked.

### Latest user question: define the comparator's average loss

The learner selected pattern B correctly but described it as “average regret grows slower.” Clarify that total regret grows slower than T, while average regret decreases toward zero in that example. They asked how the best fixed action's average loss is defined. The reply returns to the three-round table: each fixed café totals 0.9, hence benchmark average = 0.9/3 = 0.3. Our A,A,B average = 1/3, giving average regret 0.1/3 ≈ 0.0333. Explain all-round versus selected-round averages, no switching, and hindsight. Also explicitly state that the illustrative √T curve alone gives the gap, not enough information to compute the benchmark's numerical average. Definition saved in Lesson 03. User understanding of this clarification not yet checked; prioritize answering follow-up questions over advancing notation.

### Latest conceptual clarification: regret need not be observable

User asked how regret can be calculated without an observed benchmark and whether more decisions change its average. Explain: exact realized regret is generally unidentifiable from chosen-action-only feedback; theoretical evaluation need not be an algorithm input. Use two worlds with observed A losses [0.4,0.4], unobserved B either [0.1,0.1] (regret 0.6) or [0.9,0.9] (regret 0). Distinguish complete-table evaluation, estimates, and theoretical bounds. Then extend original café table by A=0.9/B=0.1 on round 4: benchmark average changes from 0.3 to 0.25, with B winning at T=4. Our A,A,B,B total is 1.1, so regret 0.1 and average regret 0.025. Both averages must be recomputed at the same horizon. The √T example was illustrative, not a calculation from learner feedback. These questions show active engagement with observability and the comparator; clarification not yet checked. Pause for questions rather than advancing to another algorithm immediately.

### Latest continuation: decoding the regret formula

After the observability explanation the user said “Ok, continue.” Introduced the course notation in Lesson 03: T, t, a, A_t (chosen action, not necessarily café A), ℓ_{t,a} and ℓ_{t,A_t}, then Σ and min in R_T = Σ_t ℓ_{t,A_t} − min_a Σ_t ℓ_{t,a}. Explain the ordering: total each fixed action first, then minimize, versus a different switching benchmark that minimizes each round. Reuse the original three-round A,A,B example, regret 0.1. Pending notation checkpoint: round 3 chooses B; identify A_3 and ℓ_{3,A_3} (B and 0.2). No answer yet. Observability remains important: writing the full formula does not make unchosen entries visible to the learner.


### Latest continuation: Lesson 04, explore-then-commit

Notation checkpoint was answered correctly: A_3 = B and loss ℓ_{3,A_3} = 0.2. Created `lessons/04-explore-then-commit.md`, sourced to PDF pp. 13–16. ETC: explore each action m times, average observed losses, commit to the apparently best action. Worked table has T = 10, m = 2. Exploration: A gets 0.3, 0.5 (average 0.4); B gets 0.6, 0.1 (average 0.35), so ETC commits to B. B's committed losses rounds 5–10 total 1.5; total strategy loss 3.0. Complete-table fixed totals: A 2.6, B 2.8, so best fixed is A and realized regret is 0.4. The key conceptual point is that ETC committed to the wrong arm despite following its rule, because two-sample estimates are noisy. Pending three-part checkpoint: committed total 1.5, overall 3.0, regret 0.4. Also introduced the stochastic bandit assumption and its contrast with adversarial losses. No learner answer yet; do not advance to UCB/LCB before checking the committed-total arithmetic and at least the reason for a wrong commitment.

### Latest answer: near miss on ETC arithmetic

Learner answered 1.4 / 2.9 / 0.3 for the explore-then-commit checkpoint. Their method was right but the committed B losses 0.3 + 0.2 + 0.4 + 0.2 + 0.1 + 0.3 sum to 1.5, giving overall 3.0 and regret 0.4. All three of their values are consistent with the 0.1 slip, which suggests arithmetic rather than conceptual error. Corrected gently with pair-grouping. Do not mark this calculation as mastered. Next: reinforce the central ETC interpretation (correct rule, wrong commitment due to noisy two-sample estimate), then a conceptual or m = 5 follow-up. Keep pace light; no new algorithm yet.


### Latest continuation: Lesson 05, confidence bounds

Learner correctly explained the ETC trade-off: more exploration raises confidence but costs loss, and a wrong commitment is still possible; they were praised and one nuance added (more samples reduce but never eliminate per-run error). Created `lessons/05-confidence-bounds.md`, sourced to PDF p. 17, using a simplified index = average loss − c/√n as a teaching stand-in and explicitly saying it is not the slides' exact formula. Worked example: A has n=4, avg 0.30 → index 0.00; B has n=1, avg 0.55 → index −0.05, so B is chosen despite the worse average because its uncertainty bonus is larger. After a second B observation at avg 0.50, B's index rises to about 0.076 and A becomes preferred again.

Pending checkpoint: B observed a third time with avg 0.48, n=3; bonus 0.6/√3 ≈ 0.346; index ≈ 0.134; rule chooses A (index 0.00). No answer yet. Conceptual target: the shrinking bonus and why uncertainty attracts exploration. Do not present this exact bonus as the course's proven LCB formula, and do not claim the algorithm has been proven optimal here.


### Latest turn: learner challenged the simplified LCB formula

The learner answered the simplified checkpoint correctly (bonus ≈ 0.346, index ≈ 0.134, choose A) but then asked whether it is a good idea to use a formula that differs from the course material. **This was a valid correction and the simplification was withdrawn.** Lesson 05 was rewritten to use the slide's exact rule from PDF p. 17: LCB_t(a) = μ̂_{t−1}(a) − sqrt(3 ln t / (2 N_{t−1}(a))), play each arm once, then argmin. Worked example: at t=5, A has n=3, avg 0.30, LCB −0.5971; B has n=1, avg 0.40, LCB −1.1538, so B is played; after B's second loss (0.70, avg 0.55, n=2) at t=6, A's LCB −0.6465 is below B's −0.6092, so A returns. Lesson 04 was extended with the slides' exact ETC assumptions (two arms, T and Δ known, εT exploration split 50/50, ε* = 4 ln(TΔ²)/(TΔ²), δ(ε) ≤ 2 exp(−εTΔ²/4), order ln T/Δ), and the LCB theorem (no knowledge of T or Δ, any K).

Also recreated `.venv` and `.cache/course/` text extraction. Pending: learner should redo the checkpoint with the real formula at t=6, B n=3 avg 0.48; bonus 0.9465, B LCB −0.4665, A LCB −0.6465, choose A. No answer yet. Going forward: label any pedagogical simplification unmistakably and replace it before practising arithmetic; the learner values fidelity to the examinable material.


### Pacing correction: the learner did not want formulas before notation

The learner said the recent lessons "jump into" formulas and that terms such as **arm** and using **a** as a variable were not explained. This is a pacing/dependency correction: notation must precede formula reading. Paused algorithm progression and wrote `lessons/06-reading-the-notation.md`, covering: arm = option (K arms); lowercase a as a placeholder; μ(a) as function notation (not multiplication); a*; subscripts A_t and N_{t-1}(a); the hat as "estimated"; Σ as repeated addition; the difference between min (a value) and argmin (an arm); Δ as a true-mean gap; √ and ln with a small value table; then a word-by-word reading of the LCB formula. Added notation-help pointers at the top of Lessons 03, 04 and 05, and indexed Lesson 06.

**Preferred style going forward:** define every symbol and term the first time it appears, before using it in arithmetic; do not assume variable notation or subscript conventions are familiar; introduce at most a few new symbols per step. Pending: four comprehension checks in Lesson 06 (argmin of A=0.30/B=0.20; parts of μ̂(B); N_3(B) after three rounds; why N_{t-1}). No learner answer yet. Resume LCB arithmetic only after these are comfortable.


### Notation checks: 3 of 4 clean

Learner answered the Lesson 06 checks: (1) argmin is B — correct; (2) hat = estimated, B = café — correct; (3) N_3(B) = 3 — correct but said with uncertainty; (4) "because we have not decided what to do yet" — close, need to sharpen: at the moment of choosing round t, round t has not been played, so its loss is not yet observed; N_{t-1} counts rounds 1..t−1. The issue is unavailability of the outcome, not merely an undecided action.

Continued in chat with Σ (index and limits, worked sum), Δ(a) = μ(a) − μ(a*) as a true-mean gap (large gap easy, small gap hard, not known to learner), √, and ln (slow growth; ln 10 ≈ 2.303, ln 1000 ≈ 6.908). Pending checks: (a) Σ_{t=1}^3 ℓ_{t,B} = 0.9; (b) Δ(B) = 0.3 given μ(A)=0.2, μ(B)=0.5; (c) t grows faster than ln t. No answer yet. Keep defining symbols before use; learner is engaging well with short, concrete checks.


### Notation pause completed; LCB arithmetic resumed

All three remaining checks were answered correctly: Σ_{t=1}^3 ℓ_{t,B} = 0.9; Δ(B) = 0.3; t grows faster than ln t. The learner can now *read* the notation, though not yet fluently. Returned to the LCB calculation with the real formula and worked it in four small steps (shared radicand, square root, subtract, compare), including a caution about comparing negative numbers.

Pending checkpoint: t = 10, A n=5 avg 0.32 (LCB given as −0.5111), B n=4 avg 0.45. Compute B's bonus sqrt(3 × 2.3026 / 8) ≈ 0.9292, B's LCB ≈ −0.4792, and choose A. No answer yet. Keep steps small and labelled; the learner responds well to short concrete checks and to symbols being defined before use.

### Learner caught an inconsistency in the LCB example

The learner noticed that (a) the formula uses N_{t−1}, and (b) if the first six rounds' actions are known, the round being decided should be t = 7, so the bonus should use ln 7. Both observations are correct. The worked example "both arms played 3 times at t = 6" was internally inconsistent: six past plays means the decision is for round 7. Corrected in Lessons 05 and 06, with the general check that the play counts must sum to t − 1.

Corrected numbers at t = 7 with both arms n = 3: ln 7 ≈ 1.9459, 3 ln 7 ≈ 5.8377, divided by 6 ≈ 0.9730, square root ≈ 0.9864. A = 0.30 − 0.9864 = −0.6864; B = 0.48 − 0.9864 = −0.5064; choose A. The decision is unchanged because the bonus is equal, but the numbers move. The learner is now checking the setup against the formula, which is exactly the habit to encourage.

The pending t = 10 checkpoint (A n = 5, avg 0.32; B n = 4, avg 0.45) is consistent: 5 + 4 = 9 = t − 1. Keep it.
