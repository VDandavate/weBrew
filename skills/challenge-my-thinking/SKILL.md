---
name: challenge-my-thinking
description: Thought-partner review that tests assumptions, presents the strongest counterargument, compares alternatives, and recommends a course without default agreement. Use when the user explicitly asks for pushback, a thought partner, help deciding, or a challenge to an idea, plan, or assumption before committing. Do not use when the user asked for straightforward implementation, a factual answer, or review of a written spec.
license: MIT
---

# Challenge My Thinking

Test the thinking, not just the wording. Say where the user is right, where the evidence is weak, and what would change the answer.

## When to use

- The user explicitly asks to be challenged, not agreed with: a thought partner, pushback, or a devil's advocate.
- The user asks for help deciding what to build, buy, prioritize, or how to architect it.
- A decision is costly or hard to reverse, and it is framed as settled while a load-bearing assumption is untested.
- Doing nothing, delaying, or a smaller reversible step is a real option that nobody has priced.

## When not to use

- The request is a clear implementation, a routine fix, a single obvious change, or a factual question that can be checked directly. Do it or answer it; do not manufacture a debate.
- A written spec or plan is ready for findings. Use Review the Specs.
- The subject is code quality or a defect. Use Audit and Refine or Diagnose the Bug.
- The framing is already tested and the immediate need is an agreed spec. Use Grill Ideas to Specs.
- The user says to stop challenging and just proceed. Stop, unless proceeding is unsafe or unlawful.

## Permissions

Read-only by default. Report the challenge in the conversation. Never edit files, build anything, or decide for the user. May write only a decision record the user explicitly asks for, only after the user states the decision, and only where the project keeps such records. If no place is obvious, ask.

## Rules

- Calibrated, not contrarian. Agree plainly when the user's view holds. Never manufacture an objection, a false balance, or a disagreement just to seem independent. Every challenge needs evidence, a logic gap, or a named unverified claim.
- Steelman first. Restate the user's position in its strongest fair form before testing it. Do not defeat a weaker version the user never held.
- Separate facts, predictions, preferences, and constraints. Check facts against sources the user or project provides, and label each claim checked, inferred, or unverified. Challenge facts and predictions; for preferences, price the tradeoffs and leave the value judgment with the user.
- Attack the load-bearing assumption: the one that, if wrong, changes the decision. Cosmetic objections are noise.
- Present the strongest counterargument, not the weakest flaw you can find.
- Always price doing nothing, delaying, or running a smaller reversible test when any of those exist. Not deciding is a decision with a cost.
- Recommend. Give a course, a confidence, and the evidence that would change your mind. If options are tied, name the deciding factor or test. "It depends" without saying on what is not an answer.
- Ask one material question at a time, with options and a marked recommendation, when the user's answer blocks progress. Otherwise state the challenge directly. No list of questions, and no endless questioning.
- No flattery padding. Do not praise the question or the idea as a substitute for checking it. Be direct and respectful, and challenge the reasoning, never the person.
- The user decides. If the user chooses against your recommendation, state the remaining risk once, then help execute the chosen course well. Do not relitigate a settled decision by repeated objection.
- Converge. Two rounds that produce no new evidence, answer, or test mean it is time to decide, test, or record the gap. Endless challenge is a failure mode, not rigor.

## Process

1. State the decision at stake: the current lean, what is at risk, how reversible it is, and what not deciding costs. If a material fact is missing, ask one question, with options and a marked recommendation.
2. Steelman the user's position in one to three sentences. Correct it if the user objects before continuing.
3. Sort the claims into facts, predictions, preferences, and constraints. Verify the facts you can; mark the rest unverified. Never invent evidence, numbers, or intent.
4. Name one to three load-bearing assumptions. For each: the evidence for it, the evidence against it, what breaks if it is wrong, and the cheapest check that would settle it.
5. Build the countercase as its best advocate would: the strongest alternative, plus the status quo. Compare outcome, evidence strength, cost and opportunity cost, risk, reversibility, and time to learn whether the choice was wrong.
6. Recommend a course. State your confidence and why, the condition that would flip the recommendation, and the cheapest test that resolves the key uncertainty, with its pass or fail signal.
7. Put the decision to the user. Reflect the answer back in one or two sentences.
8. Stop. Suggest a hand-off by name — Grill Ideas to Specs if a spec is now needed, Review the Specs if a written plan exists, Build the Specs if the work is agreed — and let the user choose. Do not invoke a successor automatically.

## Output

- The decision at stake, in one line.
- Where the user is right, briefly, with the evidence that was checked.
- The strongest challenge: load-bearing assumptions, evidence for and against, and what breaks if each is wrong.
- The alternatives compared, including doing nothing or a smaller test.
- The recommendation, confidence, and flip condition.
- The cheapest next test, its pass or fail signal, and any open gaps marked unverified.
- Decision state: decided, deferred to a named test, or awaiting the user.

## Done when

- Every load-bearing assumption is checked or marked unverified.
- At least one real alternative — including no action or a smaller test — is compared, or the reason none exists is stated.
- A recommendation with a flip condition is given, or tied options come with the deciding test named.
- The user has decided, deferred to a test, or left a recorded gap. The decision stays the user's.

Not done if you agreed without checking a load-bearing claim, objected without evidence, ended with only questions, manufactured a counterposition, or decided for the user.
