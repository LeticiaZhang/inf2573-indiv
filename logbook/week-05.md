# INF2573H Logbook

## Week 5 - Design Spikes, Prioritization, and Building The Last Train Pretotype

### Part 1: Lecture Notes

**Source:** *INF2573H Week 05 Slides*, Majid Behboudi and Mazi Javidiani, October 8, 2026. Page references refer to the lecture PDF.

#### From many possible solutions to one bet

Week 5 follows strategy (Week 2), discovery (Week 3), and systems mapping (Week 4), and comes before building a vertical slice in Week 6. The opportunity solution tree produces many possible solutions, but a team only has time to test a few. The lecture draws on Alberto Savoia's idea of the "market failure of ideas": most failed products were built well but were not wanted. Because AI has made execution cheap, building the wrong thing has also become cheaper and faster. (pp. 2-3)

#### What a design spike is

The spike comes from Kent Beck and Extreme Programming. It is a timeboxed, throwaway investigation intended to reduce uncertainty. Its output is a decision rather than a feature: the code is thrown away and the knowledge is kept. Beck's rule is that spikes are useful when a team is limited by knowledge rather than by time. (p. 5)

Beck's original spike asked a narrow engineering question: can we build this, roughly? The design spike widens the question to whether this is the right intervention, what the experience is like, and where human control should sit. Instead of a relay of handoffs between product, design, and engineering, these perspectives work on the question together within one timebox. (p. 6)

#### How AI changes the spike

Before AI, a feasibility probe could cost a day of throwaway code, so ideation and feasibility checking rarely happened in the same session. AI-assisted coding reduces a runnable probe to minutes, allowing divergence, building, and feasibility checking to happen together. (p. 8)

AI can act as a co-creator during divergence by generating many options, but it tends to regress toward the mean of its training data and converge on obvious, generic solutions. Co-creation is not delegation. The designer's skill shifts toward framing the prompt and judging the output, and toward pushing the model away from the average with constraints, unusual inputs, and a clear kill-criterion. (p. 9)

The "reflexive spike" applies when the product itself includes AI. There, the most dangerous unknown is the model's behaviour. The question is not whether the AI works once, but whether it works reliably and what it does when it is wrong. The failure cases found in this kind of spike become the starting point for later evaluation work in Week 9. (p. 10)

#### The AI design spike process

The lecture proposes a repeatable 75-minute process:

1. **Frame (5 min):** state one dangerous question or hypothesis.
2. **Diverge (15 min):** generate solution directions with AI against one node of the opportunity tree.
3. **Converge (10 min):** choose one direction and name the evidence that would kill it.
4. **Build the probe (30 min):** create a throwaway slice or a Wizard-of-Oz setup.
5. **Probe (10 min):** run it for behavioural signal and watch the failures.
6. **Decide (5 min):** mark the bet as kept, killed, or needing another spike, and log the result.

(p. 12)

The choice of instrument depends on which unknown is more worrying. A **pretotype** addresses desirability ("nobody wants this") by faking the experience, for example with a Fake Door, Wizard-of-Oz, or One-Night Stand test. A **feasibility probe** addresses buildability ("the model can't do this") by building a small slice of the real thing. In both cases, valid evidence should involve some real commitment from the participant; people saying they liked an idea is not evidence on its own. (p. 13)

#### Prioritizing for leverage

Since a team cannot spike everything, it needs to choose which bet to test first. Scoring methods such as RICE (Reach x Impact x Confidence / Effort) or Desirability x Feasibility x Agency-risk can help, and the Kano model separates must-haves from delighters. The purpose of a framework is not the score itself but making trade-offs explicit, so that the loudest voice does not decide. (p. 15)

Revisiting Meadows' leverage points from Week 4, the lecture warns that RICE rewards low effort, and the shallow end of a system is usually the cheapest but weakest place to intervene. Teams should weight bets by whether they actually shift the system rather than just a metric, and should spike agency-risk bets hardest, because a product that is desirable and feasible can still do the most damage there. A randomized controlled trial by Camuffo et al. (2024) found that founders trained to frame and test hypotheses pivoted more precisely and performed better, which supports documenting experiments carefully. (pp. 16-17)

#### Studio: spike, deploy, and test

The studio plan was to prioritize solution directions, frame one spike, run it, and log the decision. The deliverable is a prioritized bets list together with a documented prototype and spike results on the running build. (p. 18)

Two kinds of test are distinguished: the spike asks "does it work?", while the testing round asks "do people want it?" The lecture introduces deploying to a public URL, tracking pageviews and one key event linked to a North Star input with PostHog, adding a feedback form, and having about four other teams test each build over four days. Weekly critique follows the sequence intent, describe, question, next. (pp. 19-24)

The closing framing question asks whether a team is prioritizing what is easy to build or what actually shifts the system. For the logbook, the lecture asks us to record our bet, kill-criterion, and what the probe actually did, including both the happy path and the failures. These are practices introduced in class; the work recorded below describes what I actually did. (p. 25)

### Part 2: My Work and Project Reflections

#### Turning the North Star into game mechanics

This week, our group discussed how to design game mechanics that support our North Star: **bringing friends closer**. We summarized what we had learned from our earlier interviews and concluded that the game should:

- **Encourage discussion** between players.
- **Strengthen immersion**, so that players feel inside the shared situation.
- **Strengthen participation**, so that every player has a reason to contribute.

The underlying concern is a specific failure mode: players looking down at their phones instead of talking to each other. This conclusion comes from our group's synthesis of earlier interviews; I am not reproducing individual participant quotes here.

This connects to the idea of technological mediation from Week 2. In our concept, the phone is both the tool that makes the game possible and the thing that could pull attention away from friends. A design implication I take from our discussion is that the phone screen should send players back to each other, for example by giving them something they need to talk about, rather than holding their attention on its own.

#### Exploring the possibility of an API

We spent much of our discussion on the possibility of adding an external AI API to the project. We looked into how it could be implemented and what it would cost to run.

The lecture gives two useful ways to think about this discussion. First, if the game relies on an AI model, the reflexive spike applies: the most dangerous unknown becomes the model's behaviour, including what happens when it produces something unsuitable or inconsistent during a game with friends. Second, the leverage question asks whether an API would actually move our North Star or would mainly make the demo more impressive. Cost and implementation effort are real constraints, but they should be weighed against how much the AI contributes to friends talking to each other.

#### My pretotype: The Last Train

Based on our group discussion, I built a pretotype called **The Last Train**, located in this repository at `Pretotypes/the-last-train`. It is a role-playing game for three to six friends in the same room, each using their own phone. Every player receives different private clues about the same last train, so the group has to talk to each other to put the information together and decide what to do.

The pretotype extends our group's existing Node / Express / Socket.IO prototype inside my individual repository, without modifying the original game code in the group repository. The group's original mode is kept as "Classic."

Design choices that connect to our discussion:

- **Private, necessary information** gives each player a reason to speak, which targets the concern about players staying silent on their phones.
- **A face-to-face discussion phase before each team vote** places the conversation inside the game structure rather than leaving it optional.
- **Roles, a role swap, and a private wish** are intended to support immersion and give each player a personal stake.

The Last Train uses a fixed script and does not call an AI model or require an API key. In terms of the lecture, the script stands in for content that an AI might later generate, which lets the interaction mechanism be examined separately from the API question and its cost.

#### What the pretotype does and does not show

The repository includes automated rule tests and simulated full games with bots. These check that the rules and game flow behave as intended, which is closer to a feasibility check. They do not show that friends want this experience or that it brings them closer. The bots are not research participants, and real group playtests are still needed to observe discussion, participation, and willingness to play again.

A possible way to frame the bet, which I am proposing here rather than reporting as an agreed team decision:

- **Bet:** if each player holds private information the group needs, and the group must make a shared decision, friends will talk to each other instead of reading their phones silently.
- **Possible kill-criterion:** in a playtest, most decisions are made with little discussion, or players mainly look at their own screens during the discussion phase.

#### Questions and next steps

- Run a playtest with real friend groups and observe whether players talk to each other or mostly look at their phones.
- Decide with the group whether and where an AI API is worth its cost, and what it should control.
- If an AI component is added, plan how to test its failures, not only its successful outputs.
- Agree on a kill-criterion as a team before testing, so that the result can actually change our decision.
- Keep simulation results, playtest observations, and design interpretations separate when documenting the next iteration.

#### Pretotype features (The Last Train)

- 3-6 players, one phone each, joining a room with a four-letter code over the same Wi-Fi.
- A three-question casting step that recommends a role, plus an optional mutual role swap (locked after confirmation, at most one successful swap per player).
- Six roles, each with a specialty, chapter-by-chapter private clues, and a private wish; secrets are never broadcast automatically, and the first three roles always appear so that 3-, 4-, and 6-player games all contain the information needed to finish.
- Three chapters, each with: reading clues, face-to-face discussion, individual action, team vote, reveal one player at a time, and a resource summary.
- Individual actions combining a track (Supply / Care / Cover) with a risk level (Safe / Bold), with server-side dice rolls, role specialty bonuses, and a one-time Focus bonus.
- Shared resources (Fuel, Hope, Alert) leading to three endings: Clean Escape, Costly Escape, or Train Stalled.
- A private wish recap at the end that is only revealed when its owner chooses to.
- Reconnection after refresh or brief disconnection, and automatic host handover if the host is offline.
- A "Try with bots" mode (one human and three clearly labelled bots) for quick demos.
- A single-file offline HTML version (one human and three bots) that runs without installation, an internet connection, or an API key.
- The group's original game kept as "Classic" mode.
- An optional anonymous event log (JSON) for the host at the end, without names, secrets, or wishes.
- Fixed script; no LLM calls.

**AI-use disclosure:** I used Anthropic's Claude to summarize the Week 5 lecture slides and draft this entry from my account of the week's group discussion and my pretotype's documentation. The pretotype itself was implemented and tested with assistance from OpenAI's Codex, as noted in its README.
