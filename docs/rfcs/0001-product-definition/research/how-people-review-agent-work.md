# How people review the work of agents

Checked on 26 December 2026 for [issue 16](https://github.com/joaoprocopio/clave/issues/16).

People rarely check an agent step by step. They glance while it works, step in when something looks wrong, and judge the result at the end. The studies support four features: progress shown in milestones, changes marked where they happen, a view that moves only when the person asks, and a review that starts from what the task touched.

No study we found tests this with music. The music evidence is what vendors say about their own products. In this file, "documented" means that a vendor's page says it, and we ran none of the products. The studies are recent preprints, and most of them are small.

## What studies found

- **Experienced developers seldom watch.** In [interviews with 17 developers](https://arxiv.org/html/2606.05391v1), participants rarely monitored agents in real time. They reviewed the result afterwards, and the volume of agent output made that hard. They relied on plans, test results, and spot checks to save effort. The authors warn that quick scans of long tasks let subtle errors through.
- **Designers switch between watching and leaving.** In a [two-day study of 12 designers](https://arxiv.org/html/2603.02050v5) who shared a canvas with an agent, they watched in 70% of 255 turns, turned to other work in 69%, and edited alongside the agent in 34%. One turn could include all three.
- **Visible progress helps people step in.** The 10 designers in the first part of that study caught misunderstandings before the agent finished. They stopped intervening when the agent reverted or misread their own edits.
- **The useful step size varies.** The authors propose single operations when the stakes are high and grouped milestones when the person works on something else. They did not test that proposal.
- **Changes everywhere overwhelm people.** In a [document editor shared by 14 teams](https://arxiv.org/html/2509.11826), people accepted 136 agent suggestions that answered a person's comment, and 16 from comments that an agent started. Participants said that comments across the whole document were too much.
- **A map of the changes shows what went out of scope.** In a [one-week study of 12 developers](https://arxiv.org/html/2611.16293v1), a map of what the agent added, changed, and removed helped them check that it touched only the expected parts. One of them found a removed feature that way: a sound that warned users. Confidence in their own understanding grew for 10 of the 12, and trust in the agent for 2.

## How tools show an agent's work

| Tool | While the agent works | After it finishes |
| --- | --- | --- |
| [Cursor's cloud agents](https://cursor.com/docs/cloud-agent/capabilities) | The agent works on its own computer | Screenshots and videos show the result |
| [Claude Code](https://code.claude.com/docs/en/checkpointing) | Not checked | The person can restore the files to the state at a recent prompt |
| [Figma's agent](https://help.figma.com/hc/en-us/articles/37998629035799-Work-with-the-Figma-agent-in-design-files) | The person can stop it or queue more prompts | Undo in the chat reverts the latest change. To compare, the person duplicates the design first |
| [OpenAI's Skydive](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) | It acts on the person's own screen with its own cursor | Not described |
| [monody](https://monody.ai/) (DAW) | Not described | It [marks and lists the changes](https://monody.ai/blog/logic-pro-ai-features), and a Before and After switch plays both versions |
| [MAGDA](https://raw.githubusercontent.com/Conceptual-Machines/magda-core/main/docs/architecture/remote-api-contract.md) (DAW) | The agent can propose a change and wait for approval | Undo history names the author and the tracks of each step |
| [AI DAW](https://github.com/heshengtao/ai-daw) (DAW) | Edits appear live | Undo history names the agent |

### The view that jumps

Figma already separates presence from view for people. A person sees the cursors of others, and the view moves only after they [choose to follow someone](https://help.figma.com/hc/en-us/articles/360040322673-Present-to-collaborators-using-spotlight) or let a spotlight begin. A border shows whom they follow, and one click stops it.

### Before and after, by ear

monody compares a request with what was there before, but its site says to [use the switch before making more edits](https://monody.ai/). It is a commercial DAW that also accepts Claude Code and Codex. The [earlier research on DAWs](what-daws-offer-agents.md) did not include it, so [Why clave and not AI DAW or MAGDA](https://github.com/joaoprocopio/clave/issues/13) should consider it.

## Skydive

Two products have this name:

- **OpenAI's Skydive** controls the apps on a person's computer by voice or text. It sees the screen, points at things, draws on the screen, and clicks with its own cursor. Its [help page](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) tells people to watch what it does. Moving the mouse can pause it, but some actions may continue, and it may take the pointer again when the mouse stops.
- **Anything's Skydive** runs teams of agents in the cloud, each on [its own computer](https://www.skydive.com/feature/multiplayer-ai). A [news report](https://yespress.io/skydive) says that its agents stop on 4 January 2027. We saw only a search excerpt of that report.

OpenAI's Skydive differs from the model that clave has chosen. It works through the window, one visible action at a time, so the person and the agent compete for the same screen. An agent on the command line needs no screen, so the window can stay where the person left it. The idea worth keeping is that an agent can point: "look here" is useful when the person asks for it. This paragraph is our inference.

## Options for clave

| Option | What the person gets | Cost |
| --- | --- | --- |
| **Follow every step** | The window moves to each change | The view jumps, and the person cannot work at the same time |
| **Mark changes in place** | The window stays still, changed tracks and clips are marked, and following is a choice | Changes outside the view can go unnoticed until the end |
| **Work apart** | The agent works on a copy and delivers the result | The person cannot step in early, and both copies must be merged |
| **Review by result** | At the end, the person sees which tracks and sections changed, and switches between before and after | The person can miss a mistake that they do not hear, so the list of changes must be complete |

"Mark changes in place" and "Review by result" cover different moments, so clave can combine them. That combination fits the evidence best. Reading each step stays possible in the history, and nothing requires it.

## What stays open

- **Sound cannot be ignored like a screen can.** If a loop plays while the agent works, the person hears unfinished changes. No source we found studies this. clave could play each change at once, or keep playing the earlier version until the task ends.
- **A louder version may win a comparison because it is louder.** This is our inference. monody [matches the volume when it compares a master with the mix](https://monody.ai/). Its site does not say whether the Before and After switch does the same.
