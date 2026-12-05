<p align="center">
  <strong>Live page →</strong>
  <a href="https://mehejun876-del.github.io/flowerstory-showcase/"><strong>https://mehejun876-del.github.io/flowerstory-showcase/</strong></a>
</p>

# FlowerStory（花之国）— How I build it with AI

A game in progress · by **vitamin**

A 2D story game — and a record of the handoff-document system I built, with AI, so Codex and Grok Bot can work on it without inventing the layout or overstating what was tested.

## The game

FlowerStory is a 2D game of story, exploration, conversation, and light puzzles. You look around each place, talk to people, find and use items, and sometimes tend to flowers. The journey is meant to move through a castle and garden, a sewer and a theatre, a rose beach and a mermaid beach, then a forest and a stage. It is still being made and tested; the two pictures below are real in-game captures from work in progress, not a finished release.

《花之国》以剧情、探索、对话和轻量解谜为主，仍在制作中。下面只留两张实机图，后面才是这页的重点：交接文档、公式，以及我怎样用 AI 做这些事。

**Castle hall.** Stained glass, banners, and a sleeping guard.

![A castle hall with stained-glass windows, red banners, a girl in blue, and three armored guards, one of them asleep.](images/castle-hall.png)

**Rose Beach.** Meeting the painter by the sea.

![A sunlit beach where two travelers meet a mouse painter beside a potted red rose.](images/rose-beach.png)

## How I used AI to build the handoff documents

The game is only half of the work. The other half is a set of private handoff documents that every coding agent has to read before it touches the project. Those documents were not a one-time human manual. I grew them in the repo, then used AI to rewrite, audit, and keep them aligned with the actual code — and I added a checker so a pretty write-up cannot stand in for a real test.

From the git history:

- The Unity project starts in the code repository on **3 September 2026**.
- Through October, handoff pages lived inside that same repo. There is an early work-standard snapshot dated **27 September 2026**. In mid-to-late October there is a long run of handoff edits: agents were required to inventory source media, write a handoff when something actually changed, and stay on the `main` branch.
- On **29 October 2026** I moved the handoff documents into a **private** companion repository, FlowerStory-Docs, and stripped them out of the code history. The same day, the project checker `quality_check.py` was taught to look at that docs repo — it checks the recorded code SHA, the five most recent handoff entries, and whether cited code paths still exist. I also added “lane” cards for parallel agents, and a short environment note for a shared cloud computer used by Grok Bot and Codex.
- On **5–7 November 2026** the docs were rewritten leaner, with hard rules about reproduction-first debugging, writing scene values back after Play Mode, and **verification layers that must not be confused**. A v1.0 writing-decision page fixed when MASTER_HANDOFF may be updated, and when a separate verification record is required.
- On **10 November 2026** the entry file became explicitly Codex-first: AGENTS.md is the first thing every agent reads, including six mandatory rules (pixel-accurate standing is the first). Because Codex CLI only sees AGENTS.md inside the code checkout, that file is linked from the code tree into the private docs repo — otherwise the model would never see the rules.

So the documents themselves are part of the AI workflow: agents propose and tighten wording, a scoring rubric exists for auditing the two repositories, and a script refuses a “done” report that is missing evidence. After a real change, MASTER_HANDOFF and a verification record are updated; typo-only edits are not allowed to pretend to be a new milestone.

交接文档是和游戏一起用 AI 写、改、审查的：2026-10-29 起放进独立的私有仓库，并用 `quality_check.py` 检查它是否还对得上代码。之后又把规则写进 AGENTS.md，让 Codex 一开工就能读到。

## From Codex to Grok Bot

This was gradual, not a switch I flipped. The official entry file still names **Codex as the daily coding lead** (as of the last docs commit, 3 December 2026). What changed is that Grok Bot was brought under the same rules, given a shared machine, and used for parallel lanes and review — while Codex kept writing most of the game code against AGENTS.md and MASTER_HANDOFF.

![Timeline from the Unity project start in September 2026, through handoff docs growing in the code repo, the private docs repo and quality_check on 29 October, rules hardened for Codex in November, to Grok Bot being named in AGENTS.md on 30 November–December, with Codex still the daily lead.](images/diagram-timeline.png)

*Dates are from the two git histories. The last point is coexistence, not a replacement.*

- **2026-09** — The game starts as a Unity project. Early work is a single tree of scenes and scripts.
- **Sep–Oct** — I start writing handoff documents in that same repository so agents have a current picture of the project. Coding is done with OpenAI Codex, pointed at those pages. (The docs do not list a full model-by-model ladder from this period. A later review record names Codex CLI with gpt-6.2-astra, and an independent acceptance pass used GPT-6.2 Sol.)
- **2026-10-29** — The documents move to a private repo. A shared Linux cloud computer is documented for **both Grok Bot and Codex**. Lane cards appear for parallel agents (platform, shared interaction, castle, theatre/sewer, beach), with a coordinator to dispatch work and a warning — already learned that day — not to let bots chatter in a group chat just to wake each other up.
- **2026-11** — The rules get stricter and shorter. Codex is required to read AGENTS.md first. Gemini may join only when I ask, and only as reasoning help. AWS Quick is an occasional extra pair of hands, not a second lead.
- **2026-11-30** — The sixteen startup hard rules are written to bind “Codex, Gemini, Grok Bot, and any other AI.” A source review that week was drafted with Codex, checked with Gemini, and **finalized after Grok Bot verified the code line by line**. That is the clearest snapshot of the mixed setup.
- **2026-12** — Work continues on later chapters. Officially, Codex still leads day-to-day coding; Grok Bots work in lanes, help maintain the docs, and take part in reviews — all against the same handoff files.

这不是一次彻底换工具。文档到 12 月 3 日仍写「日常 Codex 主控」；Grok Bot 是在同一套规则下，到共享云电脑、分线开发和复核里来的。

## What Grok Bot actually did in this project

I only list features that appear in the handoff documents themselves. If something is a Grok Bot product feature but is not recorded here, I do not claim it.

- **One shared cloud computer.** All bots on that Linux machine share the same files, tools, and project checkout, so lane work happens on one copy of the game rather than a pile of divergent clones. Codex can use the same machine.
- **Specialized bots in parallel lanes.** L1 platform, L2 shared interaction and presentation, L3 the first half of the castle, L4 theatre and sewer, L5 the beach — plus later chapter-focused work. A coordinator dispatches tasks and is the one allowed to edit the shared handoff pages. Bots may not silently edit another lane’s files.
- **Group chat between agents.** The environment note records that lane bots were messaging and waking each other in a group. The standing rule after that is: the lead assigns work; idle bots should not be woken; lanes should not “confirm” with each other for no reason.
- **Rules that outlive a single chat.** The durable source of rules is the handoff documents (pixel-accurate standing, no silent fallbacks or wrapper-on-wrapper code, verification layers that must not be overstated). Every agent, including Grok Bot, is told that breaking any hard rule means the task is not done, even if the game “runs.”
- **Work split across machines, recorded separately.** The same project is checked on Windows, macOS, and Linux. A pass on one machine is not allowed to stand in for a pass on another. I am not claiming a remote-desktop feature beyond what those docs describe: each computer runs its own checkout and its own Unity or checker, and the evidence is written down per machine.

I do not have a repository record of scheduled background jobs, or of a model-version timeline earlier than the November 2026 review notes above.

文档里能核到的 Grok Bot 用法是：共享云电脑、按车道并行、用群沟通但要克制、和 Codex 读同一套交接规则，并在 Windows / macOS / Linux 上分别记验收。没有写进仓库的能力，这里不写。

## Formulas the documents make agents follow

When I give a reference screenshot for where a character or object should stand, agents are forbidden to “about” the position. They have to measure pixels on that picture and convert them into scene coordinates. This is hard rule 1.

$$
x = \frac{p_x - W/2}{\mathrm{PPU}}, \qquad
y = \frac{H/2 - p_y}{\mathrm{PPU}}
$$

$W$ and $H$ are the backdrop width and height in pixels; $\mathrm{PPU}$ is pixels per unit. This form assumes the backdrop is centered at the origin with scale 1; otherwise multiply by the authored scale and add its translation. Source: *rules.md*, rule 1.

$$
X_w = x_{\min} + \frac{p_x}{W} \times \mathrm{width}, \qquad
Y_w = y_{\max} - \frac{p_y}{H} \times \mathrm{height}
$$

The same conversion as used by the shared helper `BackdropPixelToWorld`, from the sprite’s world bounds. Agents must use that helper, not a private copy of the math. Source: *visual-interaction-acceptance.md*.

![Pixel-to-world standing pipeline: reference shot, pivot pixel, world coordinates via PPU, then the authored scene value. No estimates; each number in the verification record cites which image and which pixel.](images/diagram-pixel-to-world.png)

*Pixel-to-world standing. Example cited in the rule: a 192×112 backdrop at 16 PPU.*

Feet and the camera have their own written relations. The visible foot, the transform root, and the collider are not treated as the same point. The horizon line in the art is not automatically the walkable ground.

$$
F = \mathrm{FootY} - \mathrm{RootY}, \qquad
\mathrm{RootY} = \mathrm{GroundY} - F
$$

Place the root so the visible foot sits on the confirmed ground. Source: *visual-interaction-acceptance.md*.

$$
p = \frac{Y_{\mathrm{top}} - G}{H_{\mathrm{world}}}
$$

$$
G(x) = \max\{\text{top } Y \text{ of ground colliders that cover } x \text{ on this level}\}
$$

$p$ is the authored horizon ratio from the top of the backdrop (one documented room uses $98/112$). Gaps and separate floors are kept; they are not filled in. Horizon line ≠ walkable ground. Source: *room-camera.md*.

$$
S = \min\left(S_{\max},\; e \cdot H,\; e \cdot \frac{\min(W, W_{\max})}{\max(a, a_{\min})}\right)
$$

$$
C_Y = \mathrm{clamp}\bigl(G + (C_{\mathrm{ref}} - G) \cdot S / S_{\mathrm{ref}},\; \text{bottom} + S,\; \text{top} - S\bigr)
$$

Shared framing: orthographic half-height $S$, then the vertical camera center on a flat floor. Source: *room-camera.md*, “共享取景公式”.

Interaction hints and speech triangles are laid out by the author in the scene. Runtime code may show, hide, or animate them, and may ride along if a parent character moves, but it may not overwrite the hint’s own authored position or scale. Play Mode tweaks are not a save; anything that should stay has to be written back with Play off and checked after a reopen.

![Hint and foot placement: walkable ground G, character root and foot, an authored hint offset saved in the scene. Runtime may show, hide, animate, or follow a parent character; it may not overwrite the hint’s own authored transform.](images/diagram-hint-placement.png)

*Hint and bubble placement. Positions come from the reference picture or the Inspector, not from a default “raise everything” rule.*

站位按参考图逐像素换算，不估算；脚底和根坐标要分开；提示箭头的位置由作者写在场景里，运行时不得擅自改掉。文档里没有单独写成公式的「人物大小统一方程」，所以这里不编一条。

## The handoff documents, in short

**AGENTS.md** is the door. Every agent reads the hard rules there first. **MASTER_HANDOFF** is the short current-state index (what is true now, what is still open, the last five real changes). Chapter and module cards hold the standing interfaces. **verification/** records keep the evidence for one change — who ran what, on which kind of machine, and what was not tested. When several agents work at once, they use lane cards instead of reading every other lane’s pages.

| Lane | Focus |
| --- | --- |
| L1 | Platform, session, chapter jump, shared world |
| L2 | Shared interaction, dialogue, presentation, camera |
| L3 | Castle, early rooms |
| L4 | Theatre and sewer |
| L5 | Beaches and related flower work |

![Workflow loop: author shots and intent, handoff docs (AGENTS and MASTER), Codex and lanes including Grok Bot under the same rules, layered verification with no bluff, then update MASTER and the record. quality_check refuses a report that skips the evidence the change required.](images/diagram-workflow.png)

*The loop the documents describe. Pure typo edits do not get to add a “milestone” line.*

Verification is written as a ladder. A static check is not a compile, a compile is not Play Mode, and a controlled Play pass is not a player sitting down and finishing a route. Anything not run is marked untested.

> 验证分层如实写：静态门禁、编译、断言、受控 Play、F1 对照、真实入口、用户实玩，逐级写清，没做的写“未验”。禁止拿编译通过冒充 Play 通过，也禁止拿 Play 通过冒充实玩通过。
>
> AGENTS.md — hard rule on verification layers. English: write each layer honestly; never present a compile as Play, or Play as a real playthrough.

> 站位按参考图逐像素换算，不估算……再按背景的 PPU 换算成世界坐标……改的是场景或 Prefab 里的数值，不是猜一个近似值。每个数值在 verification 记录写依据（哪张图、哪个像素）。
>
> rules.md — rule 1 (abridged). English: convert standing positions pixel by pixel from the reference; record the source image and pixel for every number.

> 运行时代码不得覆盖提示自身的作者 Transform，跟随 NPC 的父层运动除外。停止 Play 后应在编辑态调整并保存，Play 期间的临时 Transform 改动不作为持久修改。
>
> interaction.md / assembly notes. English: runtime must not overwrite an authored hint transform; Play-mode nudges are not a save.

AGENTS.md 是所有 AI 的入口，MASTER_HANDOFF 只记当前状态和最近五次真正的变更。分线时走 L1–L5。验收必须分层写清，没跑过的就写未验。

## 简介（中文）

《花之国》是我一个人用 Unity 做的 2D 剧情游戏。为了让 AI 写代码时不靠猜，我把规则写进一套私有交接文档，并且用 AI 一起维护这套文档：2026 年 10 月 29 日把它拆到独立仓库，用 `quality_check.py` 检查文档是否还对得上代码；11 月把规则收成 AGENTS.md 里的硬性条款，要求 Codex 一开工就读。

工具上是逐步增加，不是换班：日常写代码仍以 Codex 为主；Grok Bot 从 10 月底起在共享云电脑上按车道并行，并在 11 月 30 日被写进同一套硬规则，也参与过对照源码的复核。站位按参考图逐像素换算，提示位置以作者在场景里的设置为准，验收不许用编译结果冒充实玩。

## Other open-source projects

[合盖助手 (Clamshell Assistant)](https://github.com/mehejun876-del/clamshell-assistant) is a macOS menu-bar app that turns clamshell running mode on or off in one click, so the Mac can keep working with the lid closed. When the mode switches, the menu-bar icon plays a MacBook Pro ↔ Mac Studio transition animation.

合盖助手是一个 macOS 菜单栏小工具，一键开关合盖运行模式；切换时图标会播放 MacBook Pro ↔ Mac Studio 的过渡动画。

---

**vitamin** · [GitHub @mehejun876-del](https://github.com/mehejun876-del) · [X @wishngs11890037](https://x.com/wishngs11890037)

Showcase only. Not a playable build. FlowerStory source and handoff documents stay private; excerpts on this page are short and scrubbed of machine paths and accounts.
