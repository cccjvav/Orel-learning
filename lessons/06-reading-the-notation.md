# Lesson 06 — How to read the notation

[Lesson index](README.md) · [Previous lesson](05-confidence-bounds.md)

**Why this lesson exists.** Lessons 03–05 introduced the course's formulas before the symbols in them had been taught. This lesson slows down and defines the vocabulary: what an arm is, what a letter like a means, what subscripts and hats do, and how to read Σ, min, argmin, √ and ln. Nothing here is new mathematics; it is the language the slides use.

Read this alongside Lessons 03–05. If a formula there looks opaque, come back here.

## 1. "Arm" means "option"

A **bandit problem** is named after a slot machine with several levers (arms). Pulling a lever gives a random payout.

In the course, an **arm** is simply **one available action**:

- Café A is one arm.
- Café B is another arm.
- With ten cafés, there are ten arms.

The slides write the number of arms as **K**. "Play each arm once" means "try every option once."

The word carries no special meaning beyond this. Arm = action = option = choice.

## 2. A letter can be a placeholder, not a thing

The symbol **a** does not name a particular arm. It stands for **any one arm** — a placeholder into which we can put A or B.

When a formula says μ(a), read it as:

> "the true mean loss **of whichever arm a is**."

So if we set a = B, then μ(a) means μ(B), the true mean loss of café B. The course also writes μ(a*) for the **best** arm; the star marks "the optimal one."

**Function notation.** Writing μ(a) does not mean multiplication. It means "apply the rule called μ to the input a." Compare with a shopping list: "price(of the item)" is a rule that takes an item and returns a number. μ is that kind of rule, but for arms.

| Symbol | Meaning | Example |
| --- | --- | --- |
| a | any one arm (placeholder) | a = B |
| μ(a) | true mean loss of arm a | μ(B) = 0.30 |
| a* | the best arm | if B is best, a* = B |
| μ(a*) | true mean loss of the best arm | 0.30 |

## 3. Subscripts mark time and identity

A small letter written low and to the right is a **subscript**. It adds information without changing the main symbol.

| Symbol | Read as | Meaning |
| --- | --- | --- |
| A_t | "A sub t" | the arm **chosen on round t** |
| A_1 | "A sub one" | the arm chosen in round 1 |
| A_3 | "A sub three" | the arm chosen in round 3 |
| N_{t-1}(a) | "N sub t minus one, of a" | how many times arm a was played **before** round t |

Note the two different jobs:

- **Capital A with a time subscript** is a *choice*: A_3 = B means "on round 3 we chose café B."
- **Lowercase a inside parentheses** is a *placeholder for an arm*, so μ(a) is a *number*.

Capital A_t and lowercase a can both refer to cafés, but they play different roles: one is the choice actually made, the other is "any given arm" in a definition.

Why N_{t-1} rather than N_t? Because when we are deciding what to play on round t, the rounds counted are only 1, 2, ..., t−1. Round t has not happened yet, so its outcome cannot be used.

## 4. A hat means "estimated"

\[
\hat{\mu}
\]

This is "mu-hat." The hat means the number was **estimated from observed data**.

- μ(a): the **true** mean loss. Unknown to the learner.
- μ̂(a): the **sample average** computed from the losses actually observed for that arm.

The hat is a reminder of the difference between reality and our current guess — exactly the distinction from Lesson 02.

## 5. Σ means "add these up"

\[
\sum_{t=1}^{T}\ell_{t,A_t}
\]

Read it as: "for rounds t = 1 through T, take the loss of the arm chosen on that round, and add them all."

It is shorthand for:

\[
\ell_{1,A_1}+\ell_{2,A_2}+\cdots+\ell_{T,A_T}
\]

The letter under Σ is the **index** that changes; the numbers show where it starts and stops.

## 6. min and argmin are different questions

Suppose two arms have these values:

| Arm | Value |
| --- | ---: |
| A | 0.30 |
| B | 0.20 |

- **min** asks: *what is the smallest value?* Answer: **0.20**.
- **argmin** asks: *which arm produces the smallest value?* Answer: **B**.

This difference matters because an algorithm must output an **action**, not a number. When the slides write

\[
A_t=\arg\min_a \mathrm{LCB}_t(a)
\]

they mean: "play the arm whose LCB value is smallest." The right-hand side names an arm.

The small **a** under min or argmin says which variable is being varied. "argmin over a" = "try every arm a, and report the one giving the smallest result."

## 7. Δ is a gap

\[
\Delta(a)=\mu(a)-\mu(a^*)
\]

This is "Delta of a." It is the **difference between an arm's true mean loss and the best arm's true mean loss**.

- For the best arm itself, the gap is 0.
- For every other arm, the gap is positive (in the loss formulation).
- A large Δ means the arm is clearly worse, so exploring it is costly.
- A small Δ means the arms are hard to tell apart, so many observations are needed.

Δ is a property of the problem, not something the learner normally knows. The slides' two-arm analysis assumes Δ is known; the LCB method does not need it.

## 8. √ and ln

**Square root**, √x, is the nonnegative number that multiplied by itself gives x:

\[
\sqrt{9}=3,\qquad \sqrt{100}=10.
\]

**Natural logarithm**, ln x, is the power to which the special number e ≈ 2.718 must be raised to give x. The values that matter here:

| x | ln x |
| ---: | ---: |
| 1 | 0 |
| 2.718 | 1 |
| 10 | about 2.303 |
| 1,000 | about 6.908 |
| 1,000,000 | about 13.816 |

The essential property: **ln grows extremely slowly.** Multiplying x by a thousand adds only about 6.9. That is why the bonus in the LCB formula grows slowly as rounds accumulate, and why regret can grow like ln T while T grows much faster.

## 9. Reading the LCB formula word by word

\[
\mathrm{LCB}_t(a)=\hat{\mu}_{t-1}(a)-\sqrt{\frac{3\ln t}{2N_{t-1}(a)}}
\]

In English, from left to right:

1. "The lower confidence bound for arm a at round t..."
2. "...equals the **average loss observed so far** for arm a..."
3. "...minus a **bonus**..."
4. "...where the bonus is the square root of: three times the log of the current round, divided by twice the number of times arm a has been played so far."
5. Then, in the algorithm: "play the arm with the **smallest** such value."

Every symbol now has a plain-language counterpart, which is the point of this lesson.

## 10. Small checks

No long arithmetic; these test reading, not calculation.

1. If A's value is 0.30 and B's value is 0.20, what is argmin? (Which arm?)
2. In μ̂(B), which part says "estimated," and which part says "of café B"?
3. If we have played café B on rounds 1, 2 and 3, and we are now deciding round 4, what is N_{3}(B)?
4. Why is it N_{t-1} and not N_t in the formula?

Reference answers: 1. B. 2. the hat marks an estimate; the parentheses name B. 3. 3. 4. round t has not happened yet, so only rounds before t can be counted.

No learner response yet.

## Progress

This lesson was written after the learner said that Lessons 03–05 moved into formulas and terms (arm, a as a variable) too quickly. It is a pause for vocabulary, not a new topic. The learner's understanding of these symbols has not yet been checked.

## Comprehension checks answered

1. argmin of A = 0.30, B = 0.20 is **B**. Correct.
2. In μ̂(B), the hat marks an estimate and the B names the café. Correct.
3. N_3(B) after B was played on rounds 1–3 is **3**. Correct, though the learner answered with mild uncertainty.
4. The learner said "because we have not decided what to do yet." This is close but should be sharpened: at the moment of choosing round t, round t has not been played, so its loss cannot yet be observed. N_{t-1}(a) counts the plays of a in rounds 1 through t−1. The count excludes round t by construction. It is not merely that a decision is pending; it is that the outcome of round t is unavailable when that decision is made.

## Continuing the notation: Σ, Δ, ln and √

**Σ (sigma)** means "add up." In

Σ_{t=1}^{3} ℓ_{t,A_t}

the letter t is the index that changes; the lower and upper marks give its starting and ending values. Written out:

ℓ_{1,A_1} + ℓ_{2,A_2} + ℓ_{3,A_3}.

With choices A, A, B and losses 0.2, 0.6, 0.2, this is 1.0.

**Δ(a) (Delta)** is the gap between an arm's true mean loss and the best arm's true mean loss:

Δ(a) = μ(a) − μ(a*).

For the best arm, Δ = 0. A large Δ means the arm is clearly worse; a small Δ means the arms are hard to tell apart, so many samples are needed. Δ is a property of the true problem; the learner does not normally know it. The two-arm ETC analysis assumes it is known; LCB does not.

**√ (square root)** asks: which nonnegative number times itself gives this? √9 = 3, √100 = 10.

**ln (natural logarithm)** is the inverse question to exponentials: to what power must e ≈ 2.718 be raised to get x? Useful values: ln 10 ≈ 2.303, ln 1,000 ≈ 6.908, ln 1,000,000 ≈ 13.816. The key property is that ln grows very slowly: a thousandfold increase in x adds only about 6.9. This is why LCB's bonus grows slowly with the round number t, and why regret bounds can contain ln T.

## Next checks

(a) Using the three-round table, compute Σ_{t=1}^{3} ℓ_{t,B}. Reference: 0.4 + 0.3 + 0.2 = 0.9.
(b) If μ(A) = 0.2 and μ(B) = 0.5, what is Δ(B)? Reference: 0.3.
(c) Which grows faster as t increases, t or ln t? Reference: t; ln t grows very slowly.

No learner response yet.

## Second set of checks answered — all correct

1. Σ_{t=1}^{3} ℓ_{t,B} = 0.4 + 0.3 + 0.2 = **0.9**. Correct.
2. Δ(B) = μ(B) − μ(A) = 0.5 − 0.2 = **0.3**, since A is the better arm. Correct.
3. **t** grows faster than ln t. Correct, with the right reason.

The notation pause can be considered complete at the level of *reading*: arms, placeholders, subscripts, hats, Σ, min/argmin, Δ, √ and ln are now usable. This is reading comprehension, not yet fluency; expect to look symbols up again.

## Returning to the LCB calculation with the real formula

### Correction: the round index must match the play counts

An earlier draft of this section used "t = 6" while giving each arm 3 plays. That is inconsistent: in an algorithm that plays exactly one arm per round, the total number of past plays must equal t − 1 (or, after the compulsory first round for each arm, whatever the counting convention gives). With 3 + 3 = 6 past plays, the round being decided is **t = 7**, not t = 6.

Consistency check to use every time: **t = (total number of plays already made) + 1.**

So take t = 7 with both arms played 3 times: A's observed average loss is 0.30, B's is 0.48.

The course formula is LCB_t(a) = μ̂_{t−1}(a) − sqrt(3 ln t / (2 N_{t−1}(a))).

**Step 1: the shared expression inside the square root.**

- ln 7 ≈ 1.9459
- 3 × 1.9459 = 5.8377
- 2 × N = 2 × 3 = 6
- 5.8377 / 6 ≈ 0.9730

**Step 2: apply the square root.** sqrt(0.9730) ≈ 0.9864. This is the bonus for any arm played 3 times at t = 7.

**Step 3: subtract from each average.**

- A: 0.30 − 0.9864 = **−0.6864**
- B: 0.48 − 0.9864 = **−0.5064**

**Step 4: choose the smaller bound.** −0.6864 is smaller than −0.5064, so the rule plays **A**.

A useful check on the sign: on the number line, −0.6864 lies to the left of −0.5064. For negative numbers, the one with the larger magnitude is smaller. This is a common place to slip when comparing LCB values.

Note that the decision itself is unchanged by the correction, because both arms received the same bonus. Only the numerical values move.

## Next checkpoint

At round t = 10, A has been played 5 times with average loss 0.32; B has been played 4 times with average loss 0.45. Use ln 10 ≈ 2.3026.

- A's LCB is 0.32 − 0.8311 = −0.5111.
- Compute B's bonus sqrt(3 × 2.3026 / (2 × 4)) and then B's LCB.
- Which arm has the smaller LCB?

Reference: 3 × 2.3026 = 6.9078; divided by 8 is 0.8635; square root ≈ 0.9292; B's LCB ≈ 0.45 − 0.9292 = −0.4792. A's −0.5111 is smaller, so A is played. No learner answer yet.
