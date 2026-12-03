# INF2573H Logbook

## Week 1 - Studio Launch and Designing Human Agency

### Part 1: Lecture Notes

**Source:** *INF2573H Week 01 Slides*, Majid Behboudi and Mazi Javidiani. Page references refer to the uploaded lecture PDF.

#### Course focus and expectations

The course explores how to design human agency into AI systems. Its central questions concern capability versus control and automation versus agency: what should an AI system do, where should people make decisions, and how can those decisions remain meaningful? The aim is to develop a working service concept supported by experiments, evidence, risk analysis, and a clear design rationale. Learning by building and thinking critically happen together throughout the term. (pp. 4-6, 29)

Assessment consists of the group project (40%), participation (20%), logbook (20%), and mini essays (20%). The slides emphasize documented learning and reasoning, including what did not work and why. Major milestones include mini essays in Weeks 5 and 10, a midpoint demo in Week 7, and a final demo in Week 12. Logbook entries should connect course ideas to decisions and disclose AI use. (pp. 7, 9-10, 41)

#### Design begins with human needs

The story of Epimetheus and Prometheus introduces making as a way for humans to respond to their limitations. The lecture connects this to Elaine Scarry's account of artifacts as responses to bodily needs and Marshall McLuhan's account of technologies as extensions of the body. A chair, coat, or lamp can be understood through the need it addresses. (pp. 13-16)

Donald Norman's door example shows how a mismatch between a person's intention and an object's cues can produce difficulty. An apparent user mistake can reveal a design problem. Design is an ongoing relationship between people, artifacts, and their use, rather than a single act of producing an object. (pp. 17-18)

#### From artifacts to systems

The four orders of design expand the scope from:

1. Communications and artifacts.
2. Services and interactions.
3. Organizations.
4. Social and systemic conditions.

These levels are interconnected. An AI interface belongs to a larger system involving users, behaviour, data, and models. Its use can change the system it operates within, so designers need to consider feedback loops and consequences beyond the immediate screen. (pp. 19-20)

#### What remains a human responsibility?

AI can speed up the production of layouts, copy, code, images, and early prototypes. The lecture identifies three continuing human responsibilities:

- **Framing:** deciding what problem deserves attention.
- **Judgment:** deciding what counts as a better outcome and for whom.
- **Responsibility:** answering for the consequences of a design.

The designer's role extends to the services, organizations, rules, and goals surrounding an artifact. Producing something quickly does not establish that it addresses the right need. (pp. 21-23, 27-29)

#### Meaningful human control

Kim Vicente's Human-tech ladder considers physical, psychological, team, organizational, and political conditions. A system needs to fit its human context across these levels. Donella Meadows' leverage points distinguish relatively shallow changes to parameters from deeper changes to goals and paradigms. (pp. 24-25)

Ashby's requisite variety provides another way to examine control: the person regulating a system needs sufficient understanding and possible responses to handle what the system can do. Simply adding an approval button does not establish meaningful human agency. Designers need to examine what people can understand, change, reject, or stop. (p. 26)

#### Building and working with AI

The studio introduces an iterative loop: describe a specific intention, generate a first version, run it, and steer the next attempt. Sketch 0 is an early, disposable prototype intended to produce learning. GitHub provides a shared record: commits create checkpoints, pushing shares changes, pulling retrieves teammates' work, and branches support experimentation. (pp. 31, 34, 39-40)

The AI-use principles include defining success before starting, treating outputs as drafts, providing useful context, and verifying in proportion to the stakes. AI assistance does not transfer responsibility. The course expects AI use alongside disclosure and independent judgment. (pp. 10, 30)

#### Lecture reflection

Setting up the group chat seemed like a small part of the week compared with learning GitHub. Vicente's team level helped me see a design choice in it. If I bring an AI-generated change to the group, someone needs a place to ask what it does and a chance to object before we build on it. GitHub can show which lines changed. Whether a teammate feels able to question those lines depends partly on how we work together.

### Part 2: My Work and Project Reflections

#### My setup and coordination work

This week, I focused on preparing my tools, establishing communication with my group, and understanding the course schedule.

- **Explored the GitHub connection:** I tried connecting my GitHub account to ChatGPT as an initial step toward using AI with my course repository.
- **Introduced myself to my groupmates:** We exchanged social media contact information and introduced ourselves.
- **Organized a group chat:** I created a shared communication space so that we could stay in touch and coordinate future project work.
- **Reviewed the syllabus:** I examined the course requirements and deadlines to plan my work across the term.

#### How our group will review changes

The lecture's discussion of the team level of a system provides a useful way to understand the group chat. Communication is part of the conditions that support a project: we need a way to ask questions, share updates, and arrange future work. Organizing that channel was a concrete contribution to our preparation.

Trying to connect GitHub with ChatGPT also relates to the distinction between AI capability and human control. For future use, a useful question is how to make AI-assisted changes easy to inspect and understand. The repository can record changes, but I still need to judge whether the content accurately represents my work and whether proposed changes serve the project.

Reviewing the syllabus helped me approach the course as a sequence of milestones. As the project develops, I can use those milestones to plan time for experimentation, feedback, and revision.

#### Open project questions

- What specific human need should our project address?
- Which decisions could AI support, and which should remain with a person?
- What information and options would someone need to meaningfully question or reject an AI suggestion?
- What evidence would show that our design helps users, beyond producing a convincing demo?

These are starting questions for future discussion, rather than settled project decisions. My recorded work this week focused on setup, communication, and planning.

#### Next steps

- Continue checking how the GitHub-ChatGPT connection can support my course workflow.
- Use the group chat to coordinate project discussions and upcoming tasks.
- Refer to the syllabus deadline plan when scheduling individual and group work.
- Record concrete design decisions, experiments, and their outcomes in later entries.

**AI-use disclosure:** I used OpenAI's Codex assistant to summarize the Week 1 lecture slides and draft and organize this entry from my activity notes, with assistance preparing the Markdown file for GitHub.

## Week 2 - Product Strategy and Choosing Our Project Direction

### Part 1: Lecture Notes

**Source:** *INF2573H Week 02 Slides*, Majid Behboudi and Mazi Javidiani, September 17, 2026. Page references refer to the lecture PDF.

#### Vision, strategy, and positioning

Product strategy begins with two questions: what is the product for and who is it for, and how will we know it is working? The lecture distinguishes three related concepts:

- **Vision:** the future the product makes possible and the human need it addresses.
- **Strategy:** the choices that guide how to achieve that future.
- **Positioning:** the context and alternatives through which the intended user understands the product's value.

A product vision describes a changed situation for users, rather than listing features. Its components include the target user, need, product category, benefit, and differentiation. (pp. 4-8)

A customer experience (CX) vision also describes how the experience should feel, its key moments, what people always control, and the principles guiding interactions. In an AI product, this includes preserving human authorship and making AI actions visible and easy to reject or undo. (pp. 9-10)

Strategy requires a diagnosis of the challenge, a choice of users and needs to serve, an advantage, and explicit trade-offs. Positioning starts with what people would otherwise use, then connects distinctive attributes to value, the people who care most, and a suitable category. These choices help a team focus its work. (pp. 11-14)

#### The North Star Metric and its inputs

A North Star Metric should capture the value people receive from a product. The lecture identifies three qualities: it reflects real user value, the team's work can influence it, and it provides an early signal of future business outcomes. Before selecting a number, the team should identify the moments in the user journey when people actually receive value. (pp. 16-18)

The framework connects three levels:

1. **North Star:** the outcome the team wants to see.
2. **Inputs:** a small set of factors the team can influence that are expected to affect that outcome.
3. **Bets:** specific changes or experiments aimed at those inputs.

Teams work on the inputs and observe whether the outcome changes. The relationship between inputs and the North Star is a hypothesis to test, not a guaranteed formula. The lecture's Netflix example illustrates how early behaviour can provide a signal of later retention. (pp. 19-22)

Inputs can be checked by asking whether the team can generate several concrete ways to influence them and whether planned features connect to an input. A candidate North Star should be revised as the team learns or changes strategy. (pp. 23-24)

#### Avoiding vanity metrics

Downloads, sign-ups, page views, or time spent may be easy to count without demonstrating that users benefited. The lecture proposes asking whether a sudden increase in a metric would necessarily mean something good happened. A useful metric needs a defensible connection to the value the product promises. (p. 25)

#### Technology shapes behaviour and agency

The lecture draws on Peter-Paul Verbeek to explain technological mediation: products shape what people perceive and do, as well as performing functions and conveying meaning. A round table can shape conversation, while a speed bump changes behaviour through its physical form. Latour's seatbelt example similarly shows how a value can be built into an artifact. (pp. 27-31)

Design choices therefore have moral consequences. A North Star Metric carries a value into everyday product decisions: optimizing time spent, for example, encourages a different product from optimizing user benefit. The key question is whether people are better off or simply more engaged. Transparency and active participation can help people retain control. (pp. 32-35)

#### Putting strategy into practice

The studio connects the strategy brief to AI-assisted building. Positioning and the North Star need to be included in the context provided to the AI so that they can influence its output. The lecture also introduces a shared-repository routine of pulling, working, committing, and pushing, with clear responsibility for each feature. These are practices introduced in class; completing them is separate from the work recorded below. (pp. 37-49)

#### Lecture reflection

I kept coming back to the difference between a long game and a good evening. If our virtual Game Master tells an entertaining story for twenty minutes and nobody speaks to a friend, session length would make that look like a success. Verbeek helped me put a question to our choice of format. When the game asks friends to vote, does it give someone a reason to ask another player what they think, or can everyone just tap and move on?

### Part 2: My Work and Project Reflections

#### How we compared project directions

This week, I brainstormed project ideas with my group members. We exchanged comments, suggestions, and possible future directions for several ideas before deciding to pursue the **virtual friend space**. We also examined the North Star Metric template and discussed what our North Star should be, although we did not finish the template.

The brainstorming notes included two directions under the broader mission of connecting people.

#### Option we explored: local discovery and activity partners

One direction would help people find places or activities that fit their immediate needs, such as a quiet place with outlets, somewhere affordable to sit, or something to do nearby. Possible filters included time, budget, weather, group size, mood, and interests.

A related community feature would let people post activities and find others to join them. Combining discovery with activity-partner posts could help people form connections through a shared activity.

The notes identified several concerns:

- Safety when arranging offline meetings with strangers.
- A cold-start problem if too few people create or respond to posts.
- Complexity around external activity data, availability, paid events, and third-party services.
- A need to investigate differentiation from existing discovery and social platforms.

These were concerns and research questions raised during ideation, rather than findings from completed user or competitor research.

#### Our choice: a shared space for existing friends

We ultimately chose the virtual friend space direction. In the brainstorming notes, this concept focuses on people who already know each other and gives them a shared interactive experience.

Friends could enter a fictional setting together, such as a fantasy world, a survival scenario, or a reality show. They could make choices, vote, and react to one another. AI could act as a Game Master, generating situations and adapting the story to the group's input.

The intended value is the interaction between friends: discovering how others think, creating conversation, and developing shared jokes and memories. The fictional world provides a setting for those interactions. These are concept possibilities, not features that we have already built or validated.

#### Where our North Star discussion stopped

We reviewed the North Star Metric template and shared our thoughts, especially about what our North Star should be. We did not complete the template or finalize a metric.

The lecture offers a useful way to continue this discussion: first describe the value friends should receive, then consider how to observe it. For this concept, the open question is how to tell whether the experience helps friends connect. Session length or the number of generated stories would be easy to count, but neither alone would show that the interaction was meaningful.

Questions I want to carry into our next discussion include:

- What would count as a valuable shared experience for a group of friends?
- How could we learn whether players felt more connected after participating?
- How could we distinguish active interaction among friends from passively consuming an AI-generated story?
- Which inputs could our design influence, and how would we test their relationship to the intended value?

These questions extend the reflection in this entry; they do not represent an agreed team metric.

#### What players should control

The distinction between vision and features helps clarify the concept: the purpose is to support connection among friends, while fictional settings, voting, and AI storytelling are possible ways to support it.

The lecture on mediation also raises a design question for this project. Assigning roles, presenting choices, or asking friends to vote may influence how they see and respond to one another. As we develop the concept, we should consider how players can question an AI-generated role, skip an uncomfortable situation, and influence the story themselves. These remain design questions to explore.

Choosing existing friend groups also narrowed who could benefit. Someone looking for a first activity partner would still need another way to meet people.

#### Next steps

- Complete the North Star template together, with a clearly defined candidate metric and its assumptions.
- Narrow the initial experience to one setting and a manageable interaction flow.
- Clarify what the AI controls and what players can change, reject, or skip.
- Gather feedback on whether the concept supports the kind of connection we intend.

**AI-use disclosure:** I used OpenAI's Codex assistant to summarize the Week 2 lecture slides and draft this entry from my activity description and brainstorming notes, including organizing follow-up reflection questions and updating the Markdown logbook.

## Week 3 - Discovery, Problem Framing, and Refining Our Scope

### Part 1: Lecture Notes

**Source:** *INF2573H Week 03 Slides*, Majid Behboudi and Mazi Javidiani, September 24, 2026. Page references refer to the lecture PDF.

#### Continuous discovery

Week 3 moves from choosing a product direction to examining it through contact with real people. A North Star represents a hypothesis about value; discovery helps test the paths toward that value. Continuous discovery involves regular customer contact by the team building the product, directed toward an outcome and better decisions. Research continues alongside development because users' situations and the team's understanding can change. (pp. 3-7)

Faster AI-assisted building does not remove the need for discovery. Human judgment is still needed to decide whose needs matter, what is worth making, and what control people gain or lose. An inexpensive build can become a research instrument for testing an idea, rather than proof that the idea is valuable. (pp. 8-10)

#### Strategic bets and the opportunity solution tree

A strategic bet is a deliberate choice made with a plan to learn, test, and revise. Teresa Torres's opportunity solution tree makes the reasoning behind those choices visible through four levels:

1. **Outcome:** the value the team wants to create.
2. **Opportunities:** unmet customer needs, pain points, or desires that could contribute to that outcome.
3. **Solutions:** possible ways to address those opportunities.
4. **Experiments:** tests of the assumptions connecting the solution, need, and outcome.

The North Star anchors the tree while the possible paths beneath it remain open. An opportunity should describe a need that could have multiple solutions. Naming a particular feature too early can hide the underlying need. (pp. 12-15)

#### Interviews should uncover experiences

Opportunities should come from real customer stories. Interviews are more useful when they explore a specific past experience than when they ask someone to predict whether they would use a proposed feature. Following the details of what happened can reveal context, difficulties, and workarounds that a general opinion misses. (pp. 16-17)

Each branch of the tree is a hypothesis: addressing a need might improve the outcome, and a proposed solution might address that need. A useful experiment should be capable of showing that an assumption is wrong. The tree should change as interviews produce new evidence. (pp. 18, 20)

#### Testing whether something is worth building

The lecture introduces Alberto Savoia's distinction between a pretotype and a prototype. A pretotype is a minimal test that gathers behavioural evidence about whether people want an idea; a prototype can explore whether it can be built and whether it works. This distinction helps separate evidence of demand from evidence of technical feasibility. (p. 19)

#### Discovery as reframing

Kees Dorst's account of design connects what is made and how it works to the value it is intended to create. In design, the desired value may be known while both the solution and working principle remain open. Discovery involves reasoning back from that value and exploring different ways to understand the situation. (pp. 21-23)

An opportunity is therefore also a frame: it makes some needs and possible solutions visible. As the team learns, the problem itself can change. Continuous discovery means revisiting that frame, rather than treating initial requirements as permanently settled. (pp. 24-26)

#### Turning interview material into evidence

The studio asks teams to connect interviews, an opportunity solution tree, and changes to the build. Opportunities should be traceable to participants' actual words. AI-assisted synthesis needs checking because it can flatten specific difficulties into generic summaries or suggest unsupported patterns. An interpretation without supporting evidence should remain an assumption. (pp. 27-32)

#### Lecture reflection

Our same-Wi-Fi decision changed the question I would ask in an interview. If friends are already in one room, what would make it worth taking out their phones? Torres's tree helped me catch an assumption in our first draft. Joining a room is a step in our solution. It tells me very little about the opportunity until I understand an actual gathering. I would start by asking about the last time friends tried to get everyone involved and what happened next.

### Part 2: My Work and Project Reflections

#### What our group completed

This week, our group completed the North Star Metric work that we had left unfinished in Week 2. We also looked at the first draft of our actual product, giving us a more concrete view of the virtual friend space.

These steps moved the project from brainstorming toward a clearer direction and an initial product draft. Completing the metric gives us a reference for future evaluation, although we still need evidence that the experience delivers the intended value.

#### Our decision to limit rooms to the same Wi-Fi

We decided that friends should connect to the same Wi-Fi network to join a room in the current project scope. Our implementation concern was that supporting long-distance connections could require access to a server and additional setup.

This was a practical scope decision based on our current implementation considerations. It establishes what we intend to support; it does not, by itself, confirm that the connection flow has been fully implemented or tested.

The choice also changes the use context we should investigate. A same-Wi-Fi experience focuses the current version on friends sharing a local network, while friends joining from separate locations fall outside this scope. A useful question for further discovery is what the virtual space adds when friends are already gathered together.

#### What the local version lets us investigate

The lecture's distinction between a solution and an opportunity is relevant here. Local connection is an implementation choice. The underlying aim remains to support interaction and shared experiences among friends.

Our technical constraint gives us a narrower situation to explore, but it is not evidence that this is the situation users value most. We can treat the local version as a strategic bet: develop a manageable experience, observe how people use it, and reconsider the scope as we learn.

Seeing the first draft also creates a chance to use the product as a research tool. Questions for future testing include whether friends understand how to join, whether the experience prompts interaction among them, and where the flow becomes confusing. These are proposed questions, not findings from completed tests.

#### My experience as an interview participant

I participated in another group's interview about attending events in the city. I found the topic interesting, and the conversation made me curious about the direction of their project.

Being a participant also prompted me to think about how to design a brief interview. Together with the lecture, this experience gives me several principles to carry into our own research:

- **Start with a concrete experience.** A question about the last time someone attended or considered an event can provide a clearer starting point than a broad question about their preferences.
- **Keep the focus manageable.** In a short interview, exploring one experience in detail may reveal more than rushing through many unrelated questions.
- **Leave room for follow-up.** Asking what happened next, what made a decision difficult, or how someone handled a problem can reveal details the initial question did not anticipate.
- **Avoid leading toward a preferred answer.** The aim should be to understand the participant's experience before asking for reactions to a proposed product.
- **Separate accounts from interpretations.** Notes should distinguish what the participant said from what the team thinks it means.

These are reflections I want to apply, rather than claims about specific questions the other group asked or shortcomings in their interview.

#### Next steps

- Check the room-joining flow under the intended same-Wi-Fi conditions.
- Use the completed North Star to guide what we observe in the first draft.
- Prepare a brief, story-based interview about a recent shared activity with friends.
- Investigate what value an on-screen shared experience could add to an in-person gathering.
- Keep technical assumptions, participant evidence, and design interpretations distinct when documenting the next iteration.

**AI-use disclosure:** I used OpenAI's Codex assistant to summarize the Week 3 lecture slides and draft this entry from my account of the week's activities, including developing reflection questions and preparing the Markdown file for GitHub.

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

#### Lecture reflection

I could make a bot finish all three chapters of my game and still learn very little about the moment I cared about. The interesting part happens between a player reading a private clue and the group casting a vote. Does anyone ask a friend what they saw? Beck's spike helped me narrow what to watch. If friends repeatedly vote without exchanging clues, that would count against my design, even if the server handles every vote exactly as intended.

### Part 2: My Work and Project Reflections

#### What our group took from the interviews

This week, our group discussed how to design game mechanics that support our North Star: **bringing friends closer**. We summarized what we had learned from our earlier interviews and concluded that the game should:

- **Encourage discussion** between players.
- **Strengthen immersion**, so that players feel inside the shared situation.
- **Strengthen participation**, so that every player has a reason to contribute.

The underlying concern is a specific failure mode: players looking down at their phones instead of talking to each other. This conclusion comes from our group's synthesis of earlier interviews; I am not reproducing individual participant quotes here.

This connects to the idea of technological mediation from Week 2. In our concept, the phone is both the tool that makes the game possible and the thing that could pull attention away from friends. A design implication I take from our discussion is that the phone screen should send players back to each other, for example by giving them something they need to talk about, rather than holding their attention on its own.

#### Our investigation of an external AI API

We spent much of our discussion on the possibility of adding an external AI API to the project. We looked into how it could be implemented and what it would cost to run.

The lecture gives two useful ways to think about this discussion. First, if the game relies on an AI model, the reflexive spike applies: the most dangerous unknown becomes the model's behaviour, including what happens when it produces something unsuitable or inconsistent during a game with friends. Second, the leverage question asks whether an API would actually move our North Star or would mainly make the demo more impressive. Cost and implementation effort are real constraints, but they should be weighed against how much the AI contributes to friends talking to each other.

#### What I built: The Last Train

Based on our group discussion, I built a pretotype called **The Last Train**, located in this repository at [Pretotypes/the-last-train](../Pretotypes/the-last-train). It is a role-playing game for three to six friends in the same room, each using their own phone. Every player receives different private clues about the same last train, so the group has to talk to each other to put the information together and decide what to do.

The pretotype extends our group's existing Node / Express / Socket.IO prototype inside my individual repository, without modifying the original game code in the group repository. The group's original mode is kept as "Classic."

Design choices that connect to our discussion:

- **Private, necessary information** gives each player a reason to speak, which targets the concern about players staying silent on their phones.
- **A face-to-face discussion phase before each team vote** places the conversation inside the game structure rather than leaving it optional.
- **Roles, a role swap, and a private wish** are intended to support immersion and give each player a personal stake.

The Last Train uses a fixed script and does not call an AI model or require an API key. In terms of the lecture, the script stands in for content that an AI might later generate, which lets the interaction mechanism be examined separately from the API question and its cost.

#### Gameplay, access, and testing features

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

#### What my tests established

The repository includes automated rule tests and simulated full games with bots. These check that the rules and game flow behave as intended, which is closer to a feasibility check. They do not show that friends want this experience or that it brings them closer. The bots are not research participants, and real group playtests are still needed to observe discussion, participation, and willingness to play again.

A possible way to frame the bet, which I am proposing here rather than reporting as an agreed team decision:

- **Bet:** if each player holds private information the group needs, and the group must make a shared decision, friends will talk to each other instead of reading their phones silently.
- **Possible kill-criterion:** in a playtest, most decisions are made with little discussion, or players mainly look at their own screens during the discussion phase.

#### Proposed playtest and next steps

- Run a playtest with real friend groups and observe whether players talk to each other or mostly look at their phones.
- Decide with the group whether and where an AI API is worth its cost, and what it should control.
- If an AI component is added, plan how to test its failures, not only its successful outputs.
- Agree on a kill-criterion as a team before testing, so that the result can actually change our decision.
- Keep simulation results, playtest observations, and design interpretations separate when documenting the next iteration.

**AI-use disclosure:** I used Anthropic's Claude to summarize the Week 5 lecture slides and draft this entry from my account of the week's group discussion and my pretotype's documentation. The pretotype itself was implemented and tested with assistance from OpenAI's Codex, as noted in its README.

## Week 6 - The Vertical Slice, Designing for AI Errors, and Settling Our Murder Mystery Mechanics

### Part 1: Lecture Notes

**Source:** *INF2573H Week 06 Slides*, Majid Behboudi and Mazi Javidiani, October 15, 2026. Page references refer to the lecture PDF.

#### From spike to slice

Week 5 asked teams to place one bet, spike it, and name in advance what would kill it. Week 6 turns the surviving bet into a **vertical slice**: one real path through the product with a real model call in it, where the interaction around that call is designed on purpose rather than left to the model. The midpoint demo in Week 7 shows this slice live, alongside the Week 4 control map. (pp. 3-4)

The lecture stresses that a working model call is not yet a product. The Week 5 probe asked "can the model do it?"; Week 6 asks whether a person can use it, both when the model is right and when it is wrong. A vertical slice runs end to end: the user starts something, the model does something real, and the user ends with something they can act on. One complete path is preferred over several half-features. (p. 6)

#### Why AI needs its own guidelines

Drawing on Amershi et al., "Guidelines for Human-AI Interaction" (CHI 2019), the lecture explains that AI systems can break established usability principles. Consistency assumes the same input gives the same output, but an AI system may respond differently over time and to different users. Error prevention assumes errors can be removed before shipping, but in a probabilistic system an error is a rate that must be designed for. Nielsen's heuristics still apply, but they say little about a component that is wrong some known fraction of the time. (p. 7)

#### The eighteen guidelines and four moments

Amershi et al. group eighteen guidelines by when they matter in an interaction:

- **Initially (G1-G2):** make clear what the system can do and how well it can do it.
- **During interaction (G3-G6):** time services to context, show what is relevant, match social norms, and mitigate social biases.
- **When wrong (G7-G11):** support efficient invocation, dismissal, and correction; scope services down when in doubt; and explain why the system did what it did.
- **Over time (G12-G18):** remember recent interactions, learn from behaviour, adapt cautiously, encourage granular feedback, convey the consequences of user actions, provide global controls, and notify users about changes.

(p. 9)

G2 is the honest guideline because it requires admitting how often the system may be wrong; in the original study it was relevant almost everywhere but violated more often than applied. The five "when wrong" guidelines are the ones products most often skip. G7 to G9 ask whether a user can ask for an AI action, ignore it, or fix it in one move. G10 (scope down when unsure) and G11 (explain why) both require the model to know when it is uncertain. G10 makes the Week 4 control boundary visible: when confidence is low, the AI should propose rather than act, and the human should confirm. (pp. 10-12)

#### Not all errors are the same

Using Google PAIR's error taxonomy, the lecture distinguishes user errors, system errors, and **context errors**, where the system works as built but guesses wrongly about what the user wants in that situation. The more important split for agency is who notices the error. A **failstate** is honest because the system knows it cannot do something. The most dangerous case is a **background error**, where neither the system nor the user notices. Designers should address that case first. (p. 13)

This leads to the week's framing question: when the AI is wrong or unsure, what does the human see, and what can they do about it? The human should be able to see that the AI might be wrong (G2), that it is unsure right now (G10), why it acted (G11), and what changed because of their own action (G16). They should be able to ignore it (G8), fix it (G9), ask again differently (G7), and turn a behaviour off globally (G17). (pp. 14, 19)

#### Feedback, prompts, and loops

Feedback should work as a control surface. A thumbs-down button that changes nothing visible teaches users that feedback is theatre. PAIR separates implicit feedback (behaviour the logs capture) from explicit feedback (what users deliberately say), and explicit feedback should visibly change something. (p. 16)

The prompt is described as design material, because it decides whether a model hedges, admits uncertainty, or quotes a source. Useful prompt elements include clear structure separating instructions from user input, diverse examples that include a good "I couldn't find that" answer, constraints and a rule for uncertainty, and grounding answers in quoted sources. (p. 17)

A single prompt has one place to go wrong: the answer. An **agent loop** (model, tool call, observation, next step) has more places to go wrong, and a wrong tool result can become a confident wrong answer later. Orchestration means deciding what the model may do on its own between check-ins with a person; each arrow in the loop is one of the Week 4 control gates, running as code. A harness combines the loop with memory, tools, and guardrails. (pp. 18, 21)

#### Studio: the vertical slice

The studio covered calling a model API: a request goes in, tokens come out, and money is spent; API keys should be stored as environment variables and never committed. The studio task was to pick one end-to-end path, wire one real AI call into it, design the wrong case, and apply at least three Amershi guidelines named by number, including at least one from G7 to G11. The recommended reading for the midpoint is Bainbridge's "Ironies of Automation," which asks whether a build quietly pushes a hard judgment onto the human at the worst moment. These are the practices introduced in class; the work recorded below describes what our group and I actually did. (pp. 19, 22-25)

#### Lecture reflection

If our game turned a friend's answer into an embarrassing clue, the person best placed to catch the mistake would also have the most to lose by correcting it in public. Bainbridge made me question when we ask someone to intervene. For our fun-fact mechanic, I would try a private preview with an option to edit or pass before the clue reaches a partner. That would let us test whether correcting the game feels socially possible as well as technically easy.

### Part 2: My Work and Project Reflections

#### The two murder mysteries our group outlined

After the Week 5 lecture, our group continued discussing game mechanics and settled on a **murder mystery** theme. Our research and outline are recorded in the "Murder mystery outline" tab of our shared brainstorming document. It develops two versions of the idea:

- **Murder at Blackwood House:** a Clue-style mystery with a fixed cast of six characters, a house map, six possible weapons, and one answer (suspect, weapon, and room). One player is secretly the murderer. The game runs over fifteen voting rounds with five-minute discussions in between, which adds up to roughly 75 minutes.
- **The Gathering:** a more flexible version for 2-6 players in the same kind of house, where the host is a non-player character. Before play, each player chooses their connection to the host, one thing they want from the evening, and one thing they do not want others to discover. Roles include the murderer, an investigator, a witness, and guests, and shared clues appear on a TV clue board.

Both versions share a structure that connects to our Week 5 conclusions: each player has private information on their phone, shared events appear on a common screen, and players discuss between rounds and decide whether to share what they know.

#### What I built: Last Light

Each of us built a pretotype to explore a concrete direction. Mine is **Last Light**, on the `codex/last-light-multiplayer` branch of our group repository. It is a six-round mystery for 4-6 friends, using one shared screen and each player's own phone. The gameplay details follow below.

In building it, I focused on the Week 5 concern that players might look at their phones instead of talking to each other. Last Light tries to keep the phone as a private source of information rather than the main place where the game happens:

- Evidence is **asymmetric**: different players hold different clues, and some records only make sense when paired with another player's record.
- Clues become public only when a player **chooses to publish them** to the shared board, so sharing is a social decision.
- **Rotating 20-second speaking turns** give every player a moment to speak, with the option to pass.
- Players keep their own names and receive a light fictional identity and motive, so they can take part **without acting or disclosing personal experiences**.

Last Light does not call an AI service. The narrative is written in advance and the rules are deterministic. Rule tests and simulated games with bots check that the game works; they do not show that friends enjoy it or feel closer afterwards. Human playtesting is still needed to judge session length, discussion quality, and balance.

#### Gameplay, player controls, and testing features

- 4-6 players, each on a private phone, plus a separate shared screen for public events; players join with a room code over the same Wi-Fi.
- A host who controls pacing from their phone without seeing other players' secrets, objectives, or clues.
- Four phone tabs: Now, My clues, Notebook, and My objective.
- A randomly chosen murderer, six shuffled fictional identities, and a distinct motive for every guest.
- Six rounds (about 35-45 minutes): envelope decision, blackout, discovery, investigation, archive decision, and final accusation.
- Three private group decisions, each with a "No preference" option.
- The murderer secretly chooses the room and weapon during the blackout (three rooms by three weapons, nine possible solutions).
- Three server-generated dice events, with possible rewards shown before rolling; low rolls never block the case.
- Asymmetric private evidence, including complementary paired records, and voluntary publishing to a persistent public board (People, Rooms, Objects, Timeline).
- Rotating 20-second speaking turns with Done and Pass options.
- An optional private notebook stored only in the player's browser.
- One optional, clearly labelled unverified statement per player in Round 4.
- Revisable final ballots with "Not enough evidence"; a strict majority of innocent guests must identify the murderer, room, and weapon correctly.
- A final reveal of the solution and evidence chain, plus a short recap with Pause, Skip, and Read again controls.
- Reconnection after reloads, a private recovery credential, and host handover after 30 seconds offline.
- Visual assets from the group's Figma design.
- A solo presentation mode with three labelled scripted bots.
- No AI service or API key; the narrative and rules are fixed.
- Rule tests and multiplayer simulations, plus a Vercel deployment configuration.

#### What we chose after comparing pretotypes

After comparing our pretotypes, the group agreed on a mechanism with **light logical deduction and heavy player interaction**:

1. **Fun-fact questions at the start.** Players answer questions about fun facts at the beginning of the game, and their answers are turned into clues.
2. **Mini-games in pairs.** Players are paired up to complete mini-games together.
3. **Split clues.** Each partner receives half of a clue, and the pair must combine their halves to see the complete clue.

Compared with the outline's fifteen-round, Clue-style structure, this moves the emphasis from solving a puzzle toward interaction between friends. It follows our North Star of bringing friends closer: the clues come from the players themselves, and the split clues create a reason for partners to talk.

#### How a generated clue could go wrong

Our current pretotypes do not include a live AI call, so we have not yet built the kind of vertical slice the studio describes. The lecture's framing question is still useful for the mechanism we chose. If AI is later used to turn players' fun-fact answers into clues, a possible wrong case is a **context error**: the AI could misread a friend's answer or produce a clue that is inaccurate or uncomfortable. If that happens without either the system or the players noticing, it becomes a **background error** inside a social game, where a misrepresented answer about a real friend could affect the group.

Applying the guidelines to that possibility suggests some questions for our design, which I am noting as ideas rather than decisions:

- **G2:** should players know that clues are generated from their answers and may not be perfect?
- **G8 and G9:** can a player reject or correct a clue built from their own answer before others see it?
- **G10:** if the AI is unsure how to use an answer, should it fall back to a simpler, pre-written clue instead of guessing?

#### Next steps for the group

- Decide whether the fun-fact clues will be written from templates or generated by an AI model, and what each option costs.
- If AI is used, design the wrong case first: what players see and what they can do when a clue is wrong.
- Choose at least three Amershi guidelines to apply to the slice, including one from G7 to G11.
- Playtest the pair mini-games and split clues to see whether partners actually talk to each other.
- Prepare the slice and control map for the Week 7 midpoint demo.

**AI-use disclosure:** I used Anthropic's Claude to summarize the Week 6 lecture slides and draft this entry from my account of the week's group work, our murder mystery outline, and my pretotype's documentation. The Last Light pretotype was built with assistance from OpenAI's Codex.

## Week 7 - Midpoint Presentation, Player Testing, and Feedback

### Part 1: Midterm Feedback Summary

**Source:** *Midterm Feedback*, summary of the feedback session on our midterm presentation, October 22, 2026. The summary was generated by Otter.ai from a recording, and reviewers are identified as Speakers 1 to 4. There was no lecture this week; each group gave a presentation instead.

#### Product concept and value

The reviewers saw the core value proposition as strong: using screens to bring people together rather than isolate them. Speaker 1 described the problem as bringing groups together rather than focusing on individuals, and noted that the concept uses friendship to push back against the social silos created by everyday screen use. Speakers 1 and 2 suggested a possible market among corporate groups for team-building, with monetization that could vary by the level of intimacy in the group, for example milder questions for workplaces and more personal ones for close friends.

#### Problem definition and presentation style

Speaker 2 felt the presentation resembled a portfolio showcase more than a pitch: it showed our process more than the product's value. The reviewers recommended establishing why the problem matters before moving to the North Star metric, and giving the problem statement more depth and urgency, for example with statistics or specific examples about social isolation.

#### User experience

Speakers 2 and 3 identified significant usability problems in the gameplay demo. The main issue was confusion about when to look at the phone and when to look at the TV, which led players to miss important information. Suggestions included:

- Using haptic feedback, such as vibrations, to signal turns and prompts on the phone.
- Moving more narrative and instructions onto the phone, so players do not have to crowd around the TV.
- Refining the visual design by reducing excess white space and improving text readability.
- Adding immersive elements, such as 3D representations of rooms or deeper characters.

Speaker 3 also noted visible improvement in visuals, sound, storytelling, and mini-games compared with the previous week, and described the onboarding, including photo integration and player setup, as "slick." They suggested that future demos simulate a real living room, and proposed an "unboxing" metaphor to help a group start the game naturally.

#### Testing strategy and social dynamics

The reviewers encouraged us to move from presenting our work toward testing the product in real settings. Speaker 4 recommended frequent "pressure testing," such as weekly gatherings in different physical setups, to see how room layouts and hardware (for example a projector versus a TV) affect play. Testing should also include different personality combinations, such as introverts and highly engaged players. Open questions included how breakout groups work and how much guidance a facilitator needs; Speaker 1 suggested a facilitator guide for social committees or group leaders.

#### Action items from the summary

- Play the game as a team before the next demo to validate the full experience.
- Improve the UX by moving clearer instructions to players' phones, clarifying each step, and adding prompts such as vibrations.
- Strengthen the opening problem framing with an explanation of why group connection matters, supported by statistics or examples.
- Test the game in different rooms, home layouts, group sizes, and personality combinations through weekly play sessions.
- Create a facilitator guide covering room setup, materials, and how to introduce the game in a fun way.

#### Midpoint feedback reflection

I wrote the introduction, so the comment about our pitch feeling like a portfolio landed on a section I could change myself. I had a sequence of project steps to explain, but a listener first needed a reason to care about the game. For the final opening, I would use one documented moment from testing, explain what it tells us about playing together, and then introduce the metric. I would need stronger evidence to make a broader claim about social isolation.

### Part 2: My Work and Project Reflections

#### Player tests Aidan and I ran

Before the presentation, Aidan and I each ran player testing of our game. We later shared the feedback from these sessions with the group and used it to decide what to change before presenting.

#### Our three preparation meetings and my presentation sections

Our group held three online meetings to prepare:

1. **Outline and roles.** We agreed on the presentation outline and divided the work. My parts were the **background**, the **introduction**, and the **next steps**. We also shared the feedback from our player testing and used it to set the direction for revisions.
2. **Slides and script.** Each of us built the slides for our assigned sections and wrote a script, and we combined the slides into one deck.
3. **Final review.** In a short final meeting, we went through the finished presentation. After a rehearsal, each of us adjusted our own section to fit the time limit.

Splitting the presentation by section let us work in parallel, while the final rehearsal helped us check that the parts fit together and stayed within time.

#### How we combined feedback

After the presentation, we combined the notes each of us had taken on feedback from the guests, the professor, and our classmates, and agreed on the directions for our next revisions.

#### What the feedback changed for me

**Problem framing.** Since I was responsible for the background and introduction, the feedback about problem definition relates most directly to my part. The reviewers wanted the "why" established before the North Star metric, and evidence that the problem is real and urgent. This connects to the Week 3 idea that opportunities should be grounded in evidence from real people, and to the Week 2 point that a product vision should describe a human need rather than a set of features. For the final presentation, the opening should argue for the need first and introduce our process and metrics afterwards.

**Phone versus TV.** The confusion about where to look is closely related to the concern that shaped our mechanics in Week 5: we wanted players to look at each other rather than down at their phones. The feedback shows a related problem: with two screens, players can also be unsure which screen matters at a given moment. Using Week 2's idea of technological mediation, the way information is split between the phone and the TV shapes where players' attention goes. The suggestions to move instructions to the phone and use vibration as a cue are ways to make each screen's role clearer, so that players spend less effort working out the interface and more time talking.

**Testing in real settings.** The push toward pressure testing in real rooms with different groups echoes the Week 5 distinction between asking "does it work?" and "do people want it?" A demo in class shows that the game runs, but it does not show how a real group in a living room experiences it. Testing different personality combinations also matters for our North Star: a game meant to bring friends closer should work for quieter players as well as for the most engaged ones.

**Process versus value.** The comment that our presentation felt like a portfolio is a useful reminder. Documenting our process is important for the course, but a pitch needs to lead with the value for the people who will play.

The workplace suggestion raised a question for me about whether a player would feel comfortable passing on a personal question with their manager in the room.

#### Priorities for the next demo

- Rework the background and introduction so the problem and its importance come before the North Star metric, supported by evidence about social connection or isolation.
- Make it clear at every step whether players should look at their phone or the TV, for example by moving instructions to the phone and testing vibration cues.
- Play the full game as a team before the next demo.
- Run play sessions in different rooms and with different group sizes and personality mixes, and record what we observe.
- Consider a short facilitator guide for setting up and introducing the game.

**AI-use disclosure:** I used Anthropic's Claude to organize the midterm feedback summary and draft this entry from my account of the week's group work. The feedback summary itself was generated by Otter.ai from a recording of the feedback session.

## Week 9 - AI Evals, a Guest Talk on Post-Training, and Adding Generative Portraits

### Part 1: Lecture Notes

**Sources:** *How do you evaluate a black box?*, Week 9 lecture slides, Majid Behboudi and Mazi Javidiani; and the guest lecture slides by Eugene Cho (Member of Technical Staff, Cohere). Page references refer to the respective PDFs.

#### What an eval is

An eval is a repeatable test of an AI system's behaviour: give it an input, capture what it produces, and grade that output against written criteria. Each eval has a test case (an input plus what success looks like), a grader (code, a model, or a person applying the criteria), and a result that can be tracked as pass or fail per case and as a rate across many runs. The lecture draws on Anthropic's "Demystifying evals for AI agents" (2026): evals turn "it seems to work" into evidence. (pp. 6, 8)

Traditional product evaluation combines research (talking to users) and analytics (watching what they do). Both assume the product behaves the same way every time, so the variation lies in the people. With an AI product, the same prompt can produce different outputs, and the process in between cannot be inspected like a screen flow. A funnel can show that a user left, but not that the answer they received was wrong. (p. 7)

A successful demo is not evidence of reliability. The lecture distinguishes **pass@k** (at least one of k tries succeeds, acceptable when a person reviews a draft) from **pass^k** (every try succeeds, which a customer-facing system needs). If each try succeeds 90% of the time, the chance that five tries in a row all succeed is only about 59%. (p. 9)

#### Read the traces first

A **trace** is the complete record of one interaction: the inputs (including instructions the product adds behind the scenes), the outputs and every intermediate step, and metadata such as timestamp, model version, tokens, and latency. Teams cannot evaluate what they did not record, so every run should be logged, different AI jobs should produce separate kinds of traces, and reading the data should be made as easy as possible (Husain). (pp. 11-12)

Before writing requirements, the lecture recommends an informal "vibe check": generate 10 to 30 inputs across personas, run them through the prototype, label each output as pass, needs edit, or fail, and note what works, what fails, and what is surprising. Failure patterns shape the quality bar, and the best outputs become the reference set. (p. 13)

#### Find the pattern

Review notes are turned into testable criteria by sourcing varied inputs, reviewing outputs with open-ended notes, and clustering similar notes into named categories with yes/no tests; patterns usually appear after 30 to 50 traces. Notes contain three kinds of signal: **hard failures** (invented facts, ignored constraints, failed tool calls), **soft issues** (technically correct but off in tone, length, or helpfulness), and **differentiators** (what is working and should be protected). (pp. 15-16)

Different roles notice different failures, so the lecture suggests a calibration exercise in which three or four people label the same 20 traces independently, compare, and refine definitions until they agree about 90% of the time. Labels should be pass or fail rather than a 1 to 5 scale, because a yes/no disagreement exposes a fuzzy definition. (p. 17)

#### Write it down: the AI PRD

In an AI-native PRD, familiar sections change: goals and metrics become an **evaluation rubric**, user stories become **golden outputs**, functional requirements become **prompt logic and tools**, open questions become a **dataset strategy**, and a new section covers **edge-case handling** for when the model fails. The PRD defines the quality bar rather than a feature list. A rubric turns intuition into a specific, measurable standard, and the dataset should start small and real, grow from real failures, and include cases where the right answer is to decline. (pp. 19-22)

#### Automate and scale

Synthetic inputs can fill gaps before launch or for rare and risky cases, built from a grid of dimensions such as persona, intent, context, and ambiguity, but they should not replace real inputs. Grading can be done by code (fast and cheap but rigid), a model judge (which must first agree with human labels), or people (slow and expensive, but the standard the others are checked against). (pp. 24-26)

Improvement happens through **hill-climbing**: make one change to a prompt, model, or tool, rerun the dataset, compare with the last version, and ship or investigate. Offline evals should be combined with monitoring in production, because real users reveal failures the dataset did not anticipate; if offline metrics improve while complaints rise, the team is measuring the wrong thing. Together these steps form an **eval flywheel**, in which every new failure becomes a new test case. Evals do not replace human judgment about what "good" means; they apply it consistently at scale. (pp. 27-29)

The closing question asks: what would count as evidence that your system is reliable enough for the humans who depend on it? The answer becomes the team's eval spec, written as three or four sentences that each become a rubric line with its own test cases. (p. 30)

#### Lecture reflection

A lobby full of portraits makes reliability feel different from choosing the nicest image for a slide. One guest might use all three redraws while everyone else is ready. Our decision to log failed attempts as well as finished pictures matters because that guest can disappear from a gallery of successful outputs. I would score whether each requested feature survives and record when a fallback was used. Those measures answer different questions about recognition and whether the group can start playing.

#### Guest lecture: Eugene Cho, Cohere

Eugene Cho works on language model post-training and coding agents at Cohere, a Canadian foundational AI lab founded in 2019. He described his path from a first-year UofT computer science student to a data annotation job found through a hackathon, then to building tools for annotators, an internship on Cohere's synthetic data team, and a full-time role working on reinforcement learning. (pp. 2-12)

He explained that a large language model generates the most probable next token, one step at a time, with the prompt included in the input at every step (autoregressive decoding). Because code is also text, models can call functions, known as **tools**. Tools help with tasks models struggle with, such as exact arithmetic, and give access to information outside their training data, such as a user's recent emails. (pp. 13-17)

Post-training teaches a model to use its knowledge and tools effectively. He noted that most of the work of training models is data and infrastructure rather than algorithms, and that capabilities are mainly advanced through **reinforcement learning**: define a set of tasks (an "RL environment"), let the agent attempt them, grade the results, reinforce behaviours that earn higher rewards, and repeat. (pp. 18-19)

This connects closely to the main lecture: grading outputs against criteria is the core of both product evals and reinforcement learning, and in both cases the quality of the result depends on how well "good" has been defined.

#### Guest lecture reflection

Cho's account made me look again at our instruction to match the game's pen-and-ink style. If I judged every portrait on style alone, I could reward the same attractive drawing over and over, even when it leaves out the glasses or clothing someone described. The revised prompt puts the player's description first. To find out whether that choice helps, I would score resemblance to the description separately from artistic consistency and compare both versions on the same inputs.

### Part 2: My Work and Project Reflections

#### Our discussion about AI and the final presentation

This week our group met to plan what needed to be done before the final presentation. From our notes:

- **Presentation format:** the final should explain the feedback we received and how we worked on it.
- **AI in the product or in operations:** we discussed whether AI should be part of the game itself or support how we run it. One idea was that AI could be especially useful for troubleshooting.
- **Customer support and a pricing model** also need to be considered.
- We noticed that most groups seemed to be using the Gemini API for their AI features.
- **Evals are needed in the final presentation**, including rubrics and criteria. If AI is not integrated into the product, we should evaluate the outputs of whatever we used AI for, and scale that feedback with evals.

The professor's feedback was that the next level for our product would be making it generative, while noting that this would be hard. We brainstormed several ways generative elements could work:

- A narrator who reacts to what players are doing in the moment.
- Using generative AI to translate our engine, game, and story into different themes, or letting players generate their own setting as a unique "skin."
- Using tools such as Codex or Gemini for visuals, directed by Claude.
- Focusing on group dynamics rather than one fixed story, so that general patterns of human behaviour can be reused across settings.

We agreed that the simplest starting point would be a **generative AI step for creating each player's character, using the visual style we had already established**.

#### What our group implemented

Our group's changes to the game this week, made with the help of Claude Code, show how these discussions turned into changes:

- **Generative portraits.** The join screen now asks each player for a name and a short description of what they look like. "Draw me" sends the description to an image model (FLUX.1 schnell on Cloudflare Workers AI), and the result is redrawn as ink on old paper and shown on the TV lobby as each guest joins. Each player can draw up to three times, and a word filter on both the phone and the server keeps rude descriptions off the TV. If the service is unavailable, out of its free allowance, or slow, the phone uses the closest pre-drawn portrait instead.
- **Logging portraits for evals.** Each drawing, or failed attempt, is now sent to PostHog's AI observability as a generation record with the prompt, the picture, latency, any error, and a prompt version, so it can be scored in PostHog's Evaluations tab.
- **Portrait prompt v2.** The prompt was revised to put the player's description first, require every described feature to appear, let the player's clothes override the default style, and match the avatar style from our Figma file. The prompt version was set to v2 so that the two versions can be compared.
- **No dead ends when drawings run out.** The three-drawing limit was enforced in the database, but the phone's own count reset on reload, so the button kept failing. The server now answers with a fallback, and the phone keeps its current portrait or uses a pre-drawn one and greys out the button.
- **Trapped Below, a second story.** A co-operative submarine story with a saboteur, paired repairs, all-hands emergencies using phone sensors, meetings, and a vote. It was designed around "one place to look": idle phones go dark and point players to the TV, while phones that need attention chime and glow.
- **Analytics restructure.** PostHog events were split into game-wide events shared by all stories and story-specific events, so the stories can be compared.

#### How I would evaluate our portraits

The portrait feature is the first place where our game depends on a model's output, so it is where the lecture applies most directly.

- **Traces.** Sending each generation to PostHog with its prompt, output, latency, error, and prompt version is a form of trace logging. It follows the lecture's point that we cannot evaluate what we did not record.
- **Hill-climbing.** Tagging the prompt as v1 or v2 makes it possible to change one thing and compare results, rather than judging the new prompt from a few examples.
- **Edge-case handling.** The fallback to pre-drawn portraits and the "out of drawings" response are designed for the cases where the model is unavailable or limits are reached, so a player is never stuck. In Week 6 terms, this is a failstate the system handles, rather than a silent failure.
- **Pass^k rather than a demo.** In a party game every player gets a portrait, so the experience depends on most portraits in a session being acceptable, not on one good example. This is closer to pass^k than pass@k.

For the final evaluation, I would also ask how long we need to retain appearance descriptions and how the cost of repeated draws changes as more groups play.

#### Next steps for evaluation and operations

- Review a set of real portrait traces as a team, label them pass or fail, and turn the patterns into a rubric.
- Compare prompt v1 and v2 using the logged traces rather than impressions.
- Decide whether to expand generative features, for example a reacting narrator or player-generated themes, given the professor's warning that this will be hard.
- Prepare an evals section for the final presentation, including criteria, rubrics, and what our traces show.
- Consider customer support and a pricing model, as listed in our discussion notes.

**AI-use disclosure:** I used Anthropic's Claude to summarize the Week 9 lecture and guest lecture slides, to review our group's commit history for the week, and to draft this entry from those materials and our group discussion notes. The commits described were made with the help of Claude Code.

## Week 10 - Agentic AI in Regulated Settings, Onboarding Design, and Testing Trapped Below

### Part 1: Lecture Notes

**Source:** Guest lecture by Amin Bagheri (Director, Data Strategy & Governance), "How to launch agentic systems in highly regulated systems (banking)." These notes are based on my own notes from the talk.

#### Active human agency in AI

The talk focused on how agentic AI systems can be introduced in a highly regulated setting such as banking, where decisions carry legal and financial consequences. The central idea was **active human agency**: people working with AI should not simply approve what it produces, but should be able to:

- **Review the evidence** before approving a decision.
- **See the sources and the uncertainty**, including data provenance, so they know where information came from and how reliable it is.
- **Challenge, pause, or escalate** when something does not look right.

#### From passive compliance to active awareness

Regulated organizations already have mandatory controls, and these should stay in place. The speaker argued that compliance should not become a passive box-checking exercise. Instead, systems should support active awareness, and be designed for people with different abilities and workloads. In practice, an AI system should help people review evidence, expose its own uncertainty, and make it easy to challenge, pause, or escalate.

#### Dividing the work between AI and humans

The talk divided responsibilities clearly:

- **AI assistance:** prepare evidence, identify gaps, and propose a draft.
- **Human authority:** check the evidence, resolve ambiguity and exceptions, and make the authorized decision.

The AI does the preparatory work, while accountability for the decision stays with a person.

#### Automation versus AI

The speaker also distinguished between a **deterministic process** (automation that follows fixed rules and gives the same result every time) and an AI model (which is probabilistic). A key design question is which steps should be controlled by humans, which can be automated with fixed rules, and which actually need AI. For example, **calculations should be done with a script, not an AI model**, because a script is exact and repeatable.

#### Connecting the talk to the course

The talk connected several earlier topics. The split between AI assistance and human authority is a concrete version of the Week 4 control map, which asks where control should sit between the system and the person. Visible sources and uncertainty match the Week 6 guidelines about showing how well a system can do something (G2) and scoping down when it is unsure (G10). The advice to use a script for calculations matches the Week 9 point that code should grade rules while models are used for judgment: deterministic tools should handle what can be made exact, and AI should be used only where judgment is needed.

#### Lecture reflection

The guessing game gave me a small example of the distinction Bagheri described. A player could tap any answer and succeed. The screen recorded an action, but it couldn't tell us whether the partners had exchanged information. I would use a fixed rule to check whether their answers match and leave it to the pair to work out the answer together. In a playtest, I would watch that conversation before treating a completed puzzle as evidence that the mechanic worked.

### Part 2: My Work and Project Reflections

#### My onboarding research and practice-round revisions

This week I focused on the game's **onboarding**. I looked at how several mobile games and apps introduce new users, including the mobile games *Arknights* and *Clash Royale*, and software such as *CapCut* and *Affinity*. A common approach across these examples is to guide new users one step at a time, drawing attention to one part of the interface and having them carry out the action themselves, rather than explaining everything at once.

Based on this research, we chose an onboarding format of an **opening intro followed by spotlight-style, step-by-step guidance**. For Murder at Marlowe Manor, this works as follows:

- **Opening intro on the TV.** Four short beats, read by the narrator, explain the situation: the dinner, the murder, how players' answers become the clues, and how to catch the murderer. Meanwhile, phones show "Eyes on the TV." The intro can be skipped or advanced with a Next button.
- **"Have you played before?"** Each phone then asks this question. Players who have played go straight to the game.
- **Spotlight practice round.** New players go through one practice round on mock screens. A spotlight highlights one part of the screen at a time, with a speech box explaining what to do there. Players must open their envelope, cut the right wire, and cast a vote themselves, and they can skip at any step.
- **Tightening the practice round.** After a first version, I shortened the practice round to six steps of one line each, taking about 30 seconds. The choice screen now says clearly that it is a practice round and offers "I know how to play," and the instruction for each step appears as a large red tag right next to the spotlight.

The step-by-step format responds to our earlier feedback that players did not always know what to do at each step. Asking players to perform each action, rather than only reading about it, is meant to help them learn by doing.

#### The guest book I added

I also added a **guest book** to Marlowe Manor. When the group enters the manor, a visitors' book opens on the TV in the game's pen-and-ink style. Each player signs on their phone using a signature pad, and their signature is written into the book beside their portrait as they sign. When everyone has signed, the book closes and is sealed with wax, and the intro begins.

The guest book has two purposes. It acts as a **ready check**, since the game starts only when everyone has signed (or the host closes the book), and it works as an **opening animation** that sets the atmosphere of the dinner party. Signing in is also a small shared moment at the start, before the game begins, which fits our aim of bringing friends together.

#### How our team clarified which screen to watch

Because the game uses two screens at once, a shared TV and each player's phone, we added cues showing which screen players should look at:

- The TV names the players who should check their phones and says what to do there.
- Phones show an "Eyes on the TV" bar when they are not needed.
- When a phone needs attention, it flashes "Your move," with a short vibration on Android.

This responds directly to our midterm feedback, where reviewers saw confusion about whether to look at the phone or the TV, and suggested moving clearer instructions to the phone and adding vibration. The cues are meant to improve the game's **usability**: players should spend less effort figuring out the interface and more time playing and talking with each other.

#### What our group found while testing Trapped Below

This week we focused on testing **Trapped Below**, the second game we had just added, and recorded the feedback in our shared document. The main themes were:

- **Instructions and onboarding.** Having only half of the instructions on each phone was confusing, text on the phone was too small, and instructions were easier to follow when broken down into steps (what is being asked, what to do). There was still no visual prompt telling players to look back at their phones. Testers suggested adding onboarding to the murder mystery and to the AI avatar step.
- **Mini-games.** Several puzzles were unclear or did not work as intended. In the guessing game, a player could tap anything and succeed, since the other player's screen only showed the question and the answer could not be checked. In the wire-cutting game, a player just cut their own favourite colour. It was not obvious that the pipe puzzle needed the phone, the oxygen bay game did not make sense, and the Morse code puzzle might be too hard and should make phones vibrate.
- **Story and roles.** The story should be woven more into Trapped Below. In a three-player game, nobody was the saboteur, and one suggestion was for the saboteur to appear later in the game.
- **Bugs and polish.** Players could not backspace when entering numbers, two of the colours did not appear, the mute button should silence both narrator and music, the volume slider did not work, and some screens still used the murder mystery's style.
- **AI avatars.** The avatar generator should avoid gore or anything inappropriate, and could be given a library of our existing avatars as a reference.

The professor also gave feedback during this session:

- **Prompts and evals.** For evals, ask Claude which parts of the prompt the model is ignoring and how to improve it. Pay close attention to the prompt's structure, since information at the top of a prompt carries more weight than information at the bottom, and tell the model explicitly not to hallucinate and why it matters. Both the prompt and the model are things we can experiment with, and the choice of model makes a large difference; Gemini may offer a free model.
- **Business model.** We should present a business model framework explaining how we arrived at our product, state what is not great about competitors to show our value, and answer whether the product can make money.

#### What I learned from the playtest

Many of the testing notes point to the same issue our onboarding work tries to solve: players need to know where to look and what to do at each step. The Trapped Below notes show that this has to be designed for every mini-game, not just at the start of the game.

The feedback on the mini-games also connects to the guest lecture. Several puzzles could be "passed" without real interaction, for example tapping anything in the guessing game or cutting any wire. If a mechanic can be completed without partners checking each other's information, it does not create the conversation our North Star depends on. Like the speaker's point about keeping human authority over decisions, our mini-games should make the players' own judgment and communication necessary, rather than letting the system accept any input.

The note about inappropriate avatars is a hard failure in the Week 9 sense: an output that breaks the product's promise. Together with the professor's advice on prompt structure, it gives us a concrete starting point for improving the avatar prompt and for the evals we need in the final presentation.

#### Fixes and follow-up work

- Rework the Trapped Below mini-games so that each one requires partners to share and check information.
- Make sure there is always a saboteur, and decide whether the saboteur should be revealed later.
- Add clearer, step-by-step phone instructions and where-to-look cues to Trapped Below.
- Fix the bugs found in testing, including number entry, missing colours, mute, and volume.
- Update the avatar prompt to block inappropriate content, and test its structure using the professor's suggestions.
- Prepare a business model framework, including a comparison with competitors, for the final presentation.

**AI-use disclosure:** I used Anthropic's Claude to organize my guest lecture notes and our Trapped Below testing feedback, and to draft this entry from my account of the week's work. The onboarding, guest book, and where-to-look features were implemented with the help of Claude Code.
