# Lesson 05 — Let uncertainty decide when to explore

[Lesson index](README.md) · [Previous lesson](04-explore-then-commit.md)

**Source:** `Online Learning Setup and Stochastic Bandits.pdf`, PDF p. 17 (LCB on losses, UCB on rewards). The numerical bonus rule below is a simplified teaching stand-in, not the exact formula from the slides.

## The limitation of explore-then-commit

ETC fixes m before it sees anything, explores exactly m times per action, and then commits forever. Two consequences:

- If one action is clearly bad after a few tries, ETC still keeps trying it until its quota is used.
- If one action is still very uncertain when the quota ends, ETC commits anyway.

A natural improvement: **let the amount of exploration depend on how uncertain we still are.**

## The idea of a confidence bound

We observe a sample average loss for each action. That average is an estimate. The true typical loss could reasonably be somewhat lower or higher.

A **confidence bound** is an optimistic edge of that plausible range:

- For **losses**, we care about the lower edge: how good could this action plausibly be?
- For **rewards**, we care about the upper edge: how good could this action plausibly be?

Less data means a wider plausible range, so the optimistic edge reaches further. More data narrows the range.

Define a simple **index** for each action:

index = observed average loss − bonus

The bonus shrinks as the number of observations n grows. A simple teaching stand-in is bonus = c / √n for some constant c. The course's actual method uses a specific formula derived from its assumptions; the shape of the idea is what matters here.

Then the rule is:

> **Choose the action with the smallest index.**

An action with a good average gets a low index. An underexplored action gets a large bonus, which lowers its index and makes it attractive. **Uncertainty itself is what earns an action another try.**

## Worked illustration

Constant c = 0.6, bonus = 0.6 / √n.

| Action | Times observed n | Observed average loss | Bonus 0.6/√n | Index |
| --- | ---: | ---: | ---: | ---: |
| A | 4 | 0.30 | 0.6/2 = 0.30 | 0.00 |
| B | 1 | 0.55 | 0.6/1 = 0.60 | −0.05 |

A has the better observed average (0.30 versus 0.55). Yet B has the **smaller index** (−0.05 < 0.00), so this rule chooses **B**.

Why? We have only one observation of B. Its true loss might be much better than 0.55 suggests, and the rule gives it credit for that possibility.

Suppose we then observe B again, and the new sample average becomes 0.50 with n = 2. The bonus falls to 0.6/√2 ≈ 0.424, so B's index becomes 0.50 − 0.424 ≈ 0.076. Now A's index 0.00 is smaller, and the rule switches back to A.

The exploration was self-correcting: B was tried because it was uncertain, and once the evidence was less encouraging, the rule stopped favouring it.

## Why this can reduce regret

ETC might waste pulls on an action that is already clearly poor, or commit too early on a noisy estimate. A confidence-bound rule spends pulls where information is scarce and stops rewarding an action once its index is no longer competitive.

That is the qualitative reason these methods achieve better regret behaviour under stochastic assumptions. The quantitative guarantee requires the specific bonus formula and a proof; we are not proving it here.

## What could go wrong

- The bound is only as good as its assumptions. With adversarial losses, "plausible range" reasoning can fail.
- Bonus too large: the rule explores for too long.
- Bonus too small: the rule commits too early, like ETC with tiny m.
- The index compares plausible best cases, so an action is abandoned only when even its optimistic case is worse than the alternative.

## Supported checkpoint

Using the same table, suppose B is observed a third time and its average loss becomes 0.48, with n = 3.

1. What is B's bonus, using 0.6/√n? (√3 ≈ 1.732)
2. What is B's index?
3. Compared with A's index of 0.00, which action would the rule choose?

Reference answers: about 0.346; about 0.134; A. No learner response yet. The conceptual point to check is why the bonus shrinks and why uncertainty attracts exploration.
