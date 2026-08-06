# Git Confidence

> An interactive Git course that turns “I know `add`, `commit` and `push`” into “I understand the history and can recover safely.”

[![Live course](https://img.shields.io/badge/live-course-e85d3f)](https://git-confidence-course.roboczymail123.chatgpt.site)
![Languages](https://img.shields.io/badge/languages-PL%20%7C%20EN%20%7C%20DA%20%7C%20DE%20%7C%20FR-2563eb)
![Lessons](https://img.shields.io/badge/lessons-16-111111)
![Missions](https://img.shields.io/badge/missions-10-111111)

[Try the public course](https://git-confidence-course.roboczymail123.chatgpt.site) · [Polski opis](#polski)

![Git Confidence overview](assets/overview.jpg)

## The problem

Many developers can commit and push but still feel unsafe when a rebase stops, a conflict appears, a commit lands on the wrong branch or history needs to be repaired.

Git Confidence teaches the mental model behind Git and immediately turns it into practice. Learners see what happens to the commit graph, execute commands in a safe simulator and solve realistic team-workflow incidents.

## What learners practise

- starting feature work from the current `develop` branch;
- switching context with commits, stash and worktrees;
- resolving merge and rebase conflicts;
- choosing between amend, revert, restore and reset modes;
- rebasing safely, including interactive rebase, fixup and autosquash;
- recovering lost commits with reflog;
- moving changes with cherry-pick;
- diagnosing regressions with bisect and blame;
- using rerere, tags, hooks, LFS and repository hygiene;
- handling monorepo workflows and destructive history rewrites safely.

## Learning experience

### Visual history

Learners compare repository state before and after merge, rebase, stash, conflict resolution and cherry-pick.

![Interactive rebase visualization](assets/history-visualizer.jpg)

### Safe training terminal

The browser-local simulator models branches, commits, files, remotes, stash, worktrees and reflog. It never executes shell commands and never touches the learner's computer.

![Guided training terminal](assets/training-terminal.jpg)

## Product scope

- 16 guided lessons from fundamentals to advanced history operations;
- 10 practical missions based on common junior and mid-level mistakes;
- a final exam and EXP-based progress;
- full Polish, English, Danish, German and French versions;
- progress stored locally in the browser;
- no accounts, backend or cloud synchronization required.

## Technology

React 19 · Next.js 16 / Vinext · TypeScript · Cloudflare Workers · deterministic JavaScript Git simulator · Node test runner

The production code and paid-course content are intentionally kept in a private repository. This public repository is the project's portfolio showcase.

## Verification

The private source repository currently passes 37 automated tests covering simulator behavior, missions, lesson labs, progress migration, all five locales and rendered metadata. Type checking, ESLint and the production build also pass.

---

## Polski

Git Confidence to interaktywny kurs, który prowadzi od podstawowych komend do bezpiecznej pracy z branchami, konfliktami, rebase, historią i odzyskiwaniem zmian.

Kurs nie ogranicza się do opisu składni. Najpierw pokazuje model mentalny i zmianę grafu commitów, następnie pozwala wykonać komendy w bezpiecznym terminalu, a na końcu sprawdza umiejętność w realistycznej misji.

### Najważniejsze elementy

- 16 lekcji od podstaw do tematów power-user;
- 10 misji z codziennej pracy juniora i mida;
- konflikty merge i rebase, amend, revert, reset, reflog i cherry-pick;
- interaktywny rebase, fixup, autosquash, rerere, bisect i worktree;
- wizualizacje historii przed i po operacji;
- bezpieczny symulator, który nie uruchamia prawdziwych poleceń;
- pełna wersja w pięciu językach;
- zapis postępu i EXP w przeglądarce.

[Uruchom publiczną wersję kursu](https://git-confidence-course.roboczymail123.chatgpt.site)

## Rights

© 2026 Michał Bandyszak. All rights reserved. Course content, visual identity and screenshots may not be copied or redistributed without permission.
