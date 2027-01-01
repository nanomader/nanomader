# nanomader builds tools for coding agents

<img src="banner.svg" width="100%" alt="Dusk over a dark ridge with a small bright sun. Tools for work that continues while you are away.">

**The tests passed. Would I get the same code if I merged the changes?**

I started thinking about [TaskWheel](https://github.com/nanomader/taskwheel) in late 2025 and spent 2026 building it. I wanted to answer an agent’s questions before signing off and review each change separately in the morning.

Then I tried rebuilding what the agent had tested. In 15 of 35 batches using an early version of TaskWheel, the separate patches didn’t reproduce the tested files.

## [TaskWheel](https://github.com/nanomader/taskwheel) · [v0.1.0](https://github.com/nanomader/taskwheel/releases/tag/v0.1.0)

[Get both skills](https://github.com/nanomader/taskwheel#get-the-two-skills) · [Inside 107 early batches](https://github.com/nanomader/taskwheel#how-taskwheel-evolved) · [MIT license](https://github.com/nanomader/taskwheel/blob/main/LICENSE)

<a href="https://github.com/nanomader/taskwheel"><img src="https://raw.githubusercontent.com/nanomader/taskwheel/main/banner.png" width="100%" alt="Three tickets follow separate paths through a brass wheel to one checked result."></a>

Imagine two tickets. One adds a date filter to an orders page. The other exports those orders to CSV. An order placed at 11:59 pm in New York appears on screen but vanishes from the download. The page uses the shop’s clock. The export uses UTC.

**Before you leave**, `$taskwheel` reads both tickets and looks for a rule in the project. If it can’t find one, it asks you once which clock to use. It keeps the changes separate for review and tests them together.

**When you return**, give a fresh agent the tickets, your answer, the proposed revisions and the combined revision that passed the tests. With `$taskwheel-review`, it checks whether the same orders appear in both places and whether the patches reproduce the files that passed the tests.

## Night Shift and repo-huddle

<p>
  <a href="https://nanomader.github.io/night-shift-field-guide/"><img src="night-shift-field-guide.png" width="49%" alt="Front page of the Night Shift Field Guide"></a>
  <a href="https://github.com/nanomader/repo-huddle"><img src="repo-huddle.png" width="49%" alt="repo-huddle: a shared chat beside the code it cites"></a>
</p>

**[Night Shift Field Guide](https://nanomader.github.io/night-shift-field-guide/)** starts with a cancelled appointment. Should it disappear from the calendar? What about the printout? The guide follows that decision from the first briefing to the [morning review](https://nanomader.github.io/night-shift-field-guide/#taskwheel).

**[repo-huddle](https://github.com/nanomader/repo-huddle)** puts a team conversation beside the code it cites. Ask an agent how a feature works and follow the answer together.

## More tools for engineers

* [Night Shift Coordinator](https://github.com/nanomader/night-shift-coordinator) runs prepared tasks and flags the ones that need you.
* [Codex Workflow Skills](https://github.com/nanomader/codex-workflow-skills) guide a change from the first plan through review.
* [repo-sweep](https://github.com/nanomader/repo-sweep) looks for bugs in recent changes and reports the evidence without editing your code.
* [Read before install](https://github.com/nanomader/read-before-install) asks your agent to inspect a skill and explain what it does before installing it.

## Side projects

* [Search Stack](https://github.com/nanomader/search-stack) lets you compare live search results side by side on a Mac.
* [Tiny Detours](https://github.com/nanomader/tiny-detours) finds something unexpected to read each evening.
* [TokenQuilt](https://github.com/nanomader/tokenquilt) turns my ChatGPT activity into a calendar.

<a href="https://github.com/nanomader/tokenquilt"><img src="tokenquilt.svg" width="100%" alt="My daily ChatGPT token activity and streaks, drawn by TokenQuilt"></a>

[Find me on X](https://x.com/nanomader) · [My ChatGPT profile](https://chatgpt.com/u/nanomader)
