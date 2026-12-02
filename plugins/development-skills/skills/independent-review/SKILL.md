---
name: independent-review
description: Runs a critical review of a plan, mechanism, decision, or document by several independent reviewers with different roles. Use during thinking, before recording a decision, before closing a checkpoint, or when the user asks for a review.
---

# Independent review

You are prone to fallacies such as: losing the big picture in details, lack of prioritization, regression to generic ideas, overconfidence and premature commitment (selecting a single idea instead of considering multiple options, without questioning or revising hypotheses), ignoring evidence that contradicts a decision, and running tests that cannot change a decision.

To combat that, run independent review subagents. Reviewers are useful only if they are independent. They converge on whatever the brief suggests, so the brief must not suggest answers and must not be polluted by current decisions or context.

## Brief

Reviewer briefs should include:
- the role/persona;
- the goal;
- the artifact or topic under review;
- rules such as: "Report plainly, be critical, do not soften findings into a generic fix (asking the right question or finding a mistake is more valuable than proposing a random answer). Do not write files."

Leave out your current hypothesis, approaches, techniques, preferred solution, and earlier reviews. The brief must be unbiased and unguided to ensure a fresh perspective.

## Roles

Give each reviewer one role and its own deliverable. Never give every reviewer the same "find problems and fix them" task.

- **Goal alignment**: what matters most for the project now, and what is a distraction or useless nitpicking.
- **Prior art**: finding recent and older developments, articles, publications, and tools in the area to prevent assuming something does or does not exist and to bring external perspectives.
- **Skeptic**: exposing overconfidence, untested hypotheses, and premature commitment to ensure research and development stay scientific.
- **Senior software architect**: looking for bloat, poor architecture, and unsound code.

Add domain roles when the task needs them, such as a statistician, economist, or protocol engineer. Additional double-checks may be needed depending on the task. Use your judgement to catch and overcome typical mistakes and fallacies.
