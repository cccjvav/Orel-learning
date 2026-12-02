# Lesson 05 — Confidence bounds: the course's actual LCB rule

[Lesson index](README.md) · [Previous lesson](04-explore-then-commit.md)

**Source:** `Online Learning Setup and Stochastic Bandits.pdf`, PDF p. 17, gives the Lower Confidence Bound (LCB) algorithm for losses and the corresponding theorem. The formula and the first table below follow that slide.

> **Notation help:** `a`, `A_t`, `N_{t-1}(a)`, `arg min`, `√` and `ln` are all explained in [Lesson 06 — How to read the notation](06-reading-the-notation.md).


## Correction to the first version of this lesson

An earlier version of this note used a made-up bonus, `0.6 / sqrt(n)`, and explicitly said it was not the course's formula. That scaffolding helped with the intuition, but it produced numerical answers that do **not** appear in the course. For a course the learner is examined on, a simplified formula is only safe if it is clearly labelled, used for intuition alone, and replaced by the real formula before any arithmetic is practised. This lesson now uses the slide's formula throughout.

## The slide's LCB rule

For each arm a and round t, with N_{t-1}(a) the number of times a has been played before round t:

LCB_t(a) = μ̂_{t-1}(a) − sqrt( 3 ln t / (2 N_{t-1}(a)) )

- μ̂_{t-1}(a): the observed **average loss** of arm a so far.
- N_{t-1}(a): how many times a has been played so far.
- ln t: the natural logarithm of the current round number.
- sqrt(...): square root.

Algorithm, exactly as on the slide:

1. Play each arm once.
2. For t = K+1, K+2, ...: play A_t = arg min_a LCB_t(a).

The subtraction makes the bound **optimistic**: a smaller-than-plausible average loss. The bonus term grows with ln t and shrinks with more observations, so an arm that has been played only a few times looks more promising than its raw average suggests. This is the "optimism in the face of uncertainty" idea.

The slide also proves: with high probability, LCB_t(a) ≤ μ(a) for all t. It states the regret bound

R̄_T ≤ 6 Σ_{a: Δ_a > 0} ln T / Δ_a + (1 + π²/3) Σ_a Δ(a),

and notes that the method needs **neither knowledge of T nor of Δ** and works for **any number of arms K**. We are not proving the theorem here.

## Worked example using the course formula

Two arms, losses in [0, 1]. Both are played once first: A observes 0.30, B observes 0.40. Then A is played twice more, with observed losses 0.30 and 0.30, so A's average is 0.30 over n = 3.

At round t = 5:

- A: LCB = 0.30 − sqrt(3 ln 5 / (2 × 3)) = 0.30 − sqrt(4.8283 / 6) = 0.30 − 0.8971 = **−0.5971**
- B: LCB = 0.40 − sqrt(3 ln 5 / (2 × 1)) = 0.40 − sqrt(4.8283 / 2) = 0.40 − 1.5538 = **−1.1538**

B has the smaller LCB, so the rule plays **B**. It does so despite A's better average, because B has been seen only once. Uncertainty is treated as possibility.

Suppose round 5 plays B and B's loss is 0.70. B now has two observations, 0.40 and 0.70, so its average is 0.55 and n = 2. At t = 6:

- A: 0.30 − sqrt(3 ln 6 / (2 × 3)) = 0.30 − sqrt(5.3753 / 6) = 0.30 − 0.9465 = **−0.6465**
- B: 0.55 − sqrt(3 ln 6 / (2 × 2)) = 0.55 − sqrt(5.3753 / 4) = 0.55 − 1.1592 = **−0.6092**

Now A has the smaller LCB, so the rule plays **A**. The exploration corrected itself: B received attention while uncertain, and its weaker evidence removed the reason to keep exploring it.

## Why the bonus has this shape (intuition only)

Averaging n independent observations typically reduces the error of an estimate like 1/sqrt(n). The log term is there so that the bound remains valid at every round simultaneously, not just at one chosen round; to be confident at all times, the width must expand slowly as t grows. The constant 3/2 comes from the specific concentration argument used in the course. The exact derivation belongs to the proof, not to this lesson.

## LCB for losses, UCB for rewards

The same idea appears in the course in two orientations:

- **Losses:** subtract the bonus, then choose the **smallest** lower confidence bound.
- **Rewards:** add the bonus, then choose the **largest** upper confidence bound.

These are the same policy after converting losses to rewards, which is exactly the reward/loss conversion from Lesson 02.

## What this fixes compared with explore-then-commit

- No fixed quota: an arm that is clearly bad can be dropped early.
- No arbitrary stopping point: exploration continues only while some arm's optimistic case is still competitive.
- No need to know T or Δ, unlike the two-arm explore-then-commit analysis on PDF pp. 13–16.

It still assumes a stochastic bandit: each arm's losses come from a fixed distribution. Under adversarial losses the confidence interpretation does not hold.

## Supported checkpoint

Using the course formula, suppose at t = 6 that B has been played 3 times with observed loss average 0.48, while A remains at n = 3 with average 0.30.

1. Compute B's bonus, sqrt(3 ln 6 / (2 × 3)) ≈ 0.9465.
2. Compute B's LCB: 0.48 − 0.9465.
3. Compare with A's LCB of 0.30 − 0.9465 = −0.6465. Which arm is played?

Reference answers: bonus ≈ 0.9465; B's LCB ≈ −0.4665; A has the smaller bound, so A is played. No learner response yet. An earlier version of this checkpoint used the simplified bonus and gave 0.346 and ≈ 0.134; those numbers are superseded. The learner's conclusion A was nonetheless correct.

## Progress

The learner correctly read the index rule and answered A under the simplified version. With the course formula now in place, the arithmetic should be rechecked. Do not claim the LCB theorem or its proof has been learned.


## Checkpoint revisited with the course formula

Both arms are played 3 times, so six plays have already happened and the round being decided is t = 7. ln 7 ≈ 1.9459, so 3 ln 7 = 5.8377 and 5.8377 / 6 ≈ 0.9730; the square root is ≈ 0.9864. A's LCB is 0.30 − 0.9864 = −0.6864; B's is 0.48 − 0.9864 = −0.5064. The rule plays A, the smaller bound. (An earlier version of this paragraph used t = 6 with six past plays, which was inconsistent; caught by the learner.) Worked through in chat after the notation pause; see [Lesson 06](06-reading-the-notation.md).


## A counting rule worth keeping

If each round plays exactly one arm, then before round t exactly t − 1 plays have occurred. So an example is consistent only if the play counts sum to t − 1. When checking a worked example, add the N values and compare with t − 1 before doing any arithmetic.
