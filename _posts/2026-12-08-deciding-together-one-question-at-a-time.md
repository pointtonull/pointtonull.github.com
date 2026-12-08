---
layout: post
title: Deciding together with an AI, one question at a time
description: Why I am building decide, a Claude Code skill and a few terminal tools for making a decision together with an AI.
---

I am building [decide](https://github.com/pointtonull/decide): a Claude Code skill and a few terminal tools for making a
decision *together* with an AI. The AI asks one question at a time, you answer on a small terminal screen, and it does
not know the answer in advance. It is also one piece of something bigger; more on that at the end.

## Why

Two books set the direction. In *Co-Intelligence*, Ethan Mollick argues for working with AI as a partner, with a human
in the loop: the AI does what it is good at, and the judgment stays yours. In *Think Again*, Adam Grant asks us to think
like scientists, to treat our opinions as hypotheses and look for evidence against them, and shows that good questions
change minds better than good arguments.

Together they describe the AI I want next to me when I decide: one that helps me think, not one that thinks for me. An
AI that offers its answer first makes it easy to stop thinking.

Existing tools each miss a piece. A batch interviewer asks many questions per round and brings its own recommended
answer. A thinking-partner skill asks one question at a time but works through a catalogue of mental models and writes
nothing down. Claude Code's built-in multiple-choice prompt has no ranking, no bisection and no way to edit the options.

## The idea

- **One question per turn**: the one most likely to change the decision, weighed against what it costs to answer.
- **No recommendation until you ask for one.** The decision is yours; the AI looks facts up instead of asking you for
  them.
- **Look for the case against:** one disconfirming question per round, such as "what would have to be true for this to
  be terrible?"
- **Eliminate before ranking:** cheap yes/no filters first, expensive comparisons only for the finalists.
- **Stop at the decision boundary:** once no remaining doubt could change the choice, not when every uncertainty is
  gone.
- **The outcome is written down** as a short decision record.

The first three come from the books: Mollick's human in the loop, and Grant's habit of asking rather than telling and
of looking for what would prove you wrong.

## Where it stands

It is early. The yes/no and choose screens run; ranking, bisection and the skill itself are still to come. Each screen
is a plain command: the question and options go in, and the answer comes out as a JSON file that any script can read:

```sh
echo "Is a week enough to try it?" | uv run decide-yesno --output answer.json   # press y, n or d (depends)
```

Every screen will get an `[e]` key that opens the options in `$EDITOR` and reloads them.

The design lives in the repository's `decisions/` folder, in the same kind of short decision record the skill will
write. It is MIT licensed.

## What comes next

decide is not the whole story. It is one piece of a larger project I have been building alongside it: **TodoNauta**,
where my AI sessions and I work from the same task list, each session on its own task, and every decision that is mine
comes back to me as a question, not an answer.

It is almost ready to see the light of day. More very soon. ❄️
