---
layout: post
title: "TodoNauta, an early demo: a task list that is a text file, shared by you and your Claude Code sessions"
description: An early demo of TodoNauta, a TODO.md that you and your Claude Code sessions work from, in four short clips. More to follow soon.
---

*This is an early demo. I built TodoNauta (`tn`) for myself, only part of it is built, and more is coming soon. I'm posting it now to find out whether anyone else would want it.*

The name nods to *El Eternauta*: don't panic, take the impossible one small win at a time.

What it is: a `TODO.md` that you and your Claude work together from. The clips below are real recordings of a real terminal, on my own projects.

- One markdown file, one task per line: `[-]` in progress, `[b]` blocked, `[x]` done.
- `tn todo claude "rate limits"` starts a session on one task. That session owns it. A plugin hands every session the head of the list and marks its task `[b]` if it closes first.
- `tn todo done` marks it finished, and an optional review makes a fresh reviewer try to break the claim first.

  ![tn todo: start a task, then finish it](/images/posts/todonauta-early-demo/todo.gif){: style="max-width:100%;height:auto"}

- `tn ask` turns Claude's questions into a markdown form in an nvim split: fill it in, `:wq` sends it.

  ![tn ask: a question as a markdown form in nvim, answered with :wq](/images/posts/todonauta-early-demo/ask.gif){: style="max-width:100%;height:auto"}

- A picker (fzf) over your projects: open tasks, tasks done this week, git state. The keys pressed show under the window.

  ![tn: the project picker, sorted by column, filtered, then a project's TODO.md](/images/posts/todonauta-early-demo/picker.gif){: style="max-width:100%;height:auto"}

- FaustiMode (iTerm2 only) brings the session that is waiting for you to the front. In this clip the tabs stand in for Claude sessions.

  ![FaustiMode: a session's turn ends and its tab comes to the front; answer it and the next one waiting does](/images/posts/todonauta-early-demo/fausti.gif){: style="max-width:100%;height:auto"}

You decide what comes next: nothing picks your next task for you.

What it needs: Python 3.11+, fzf, Claude Code, and nvim. I run it on macOS and haven't tried it elsewhere.

More to follow soon, starting with whatever part of this you tell me you'd use. So:

1. Would you try it?
2. Which part would you want first: the list with the plugin, the picker, the question form or FaustiMode?
3. Is needing nvim and Claude too narrow?
