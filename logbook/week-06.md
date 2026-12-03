# INF2573H Logbook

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

### Part 2: My Work and Project Reflections

#### Choosing the murder mystery theme

After the Week 5 lecture, our group continued discussing game mechanics and settled on a **murder mystery** theme. Our research and outline are recorded in the "Murder mystery outline" tab of our shared brainstorming document. It develops two versions of the idea:

- **Murder at Blackwood House:** a Clue-style mystery with a fixed cast of six characters, a house map, six possible weapons, and one answer (suspect, weapon, and room). One player is secretly the murderer. The game runs over fifteen voting rounds with five-minute discussions in between, which adds up to roughly 75 minutes.
- **The Gathering:** a more flexible version for 2-6 players in the same kind of house, where the host is a non-player character. Before play, each player chooses their connection to the host, one thing they want from the evening, and one thing they do not want others to discover. Roles include the murderer, an investigator, a witness, and guests, and shared clues appear on a TV clue board.

Both versions share a structure that connects to our Week 5 conclusions: each player has private information on their phone, shared events appear on a common screen, and players discuss between rounds and decide whether to share what they know.

#### Exploring directions through individual pretotypes

Each of us built a pretotype to explore a concrete direction. Mine is **Last Light**, on the `codex/last-light-multiplayer` branch of our group repository. It is a six-round mystery for 4-6 friends, using one shared screen and each player's own phone. Its features are listed at the end of this entry.

In building it, I focused on the Week 5 concern that players might look at their phones instead of talking to each other. Last Light tries to keep the phone as a private source of information rather than the main place where the game happens:

- Evidence is **asymmetric**: different players hold different clues, and some records only make sense when paired with another player's record.
- Clues become public only when a player **chooses to publish them** to the shared board, so sharing is a social decision.
- **Rotating 20-second speaking turns** give every player a moment to speak, with the option to pass.
- Players keep their own names and receive a light fictional identity and motive, so they can take part **without acting or disclosing personal experiences**.

Last Light does not call an AI service. The narrative is written in advance and the rules are deterministic. Rule tests and simulated games with bots check that the game works; they do not show that friends enjoy it or feel closer afterwards. Human playtesting is still needed to judge session length, discussion quality, and balance.

#### The mechanism we settled on

After comparing our pretotypes, the group agreed on a mechanism with **light logical deduction and heavy player interaction**:

1. **Fun-fact questions at the start.** Players answer questions about fun facts at the beginning of the game, and their answers are turned into clues.
2. **Mini-games in pairs.** Players are paired up to complete mini-games together.
3. **Split clues.** Each partner receives half of a clue, and the pair must combine their halves to see the complete clue.

Compared with the outline's fifteen-round, Clue-style structure, this moves the emphasis from solving a puzzle toward interaction between friends. It follows our North Star of bringing friends closer: the clues come from the players themselves, and the split clues create a reason for partners to talk.

#### Connecting the mechanism to the lecture

Our current pretotypes do not include a live AI call, so we have not yet built the kind of vertical slice the studio describes. The lecture's framing question is still useful for the mechanism we chose. If AI is later used to turn players' fun-fact answers into clues, a possible wrong case is a **context error**: the AI could misread a friend's answer or produce a clue that is inaccurate or uncomfortable. If that happens without either the system or the players noticing, it becomes a **background error** inside a social game, where a misrepresented answer about a real friend could affect the group.

Applying the guidelines to that possibility suggests some questions for our design, which I am noting as ideas rather than decisions:

- **G2:** should players know that clues are generated from their answers and may not be perfect?
- **G8 and G9:** can a player reject or correct a clue built from their own answer before others see it?
- **G10:** if the AI is unsure how to use an answer, should it fall back to a simpler, pre-written clue instead of guessing?

#### Questions and next steps

- Decide whether the fun-fact clues will be written from templates or generated by an AI model, and what each option costs.
- If AI is used, design the wrong case first: what players see and what they can do when a clue is wrong.
- Choose at least three Amershi guidelines to apply to the slice, including one from G7 to G11.
- Playtest the pair mini-games and split clues to see whether partners actually talk to each other.
- Prepare the slice and control map for the Week 7 midpoint demo.

#### Pretotype features (Last Light)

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

**AI-use disclosure:** I used Anthropic's Claude to summarize the Week 6 lecture slides and draft this entry from my account of the week's group work, our murder mystery outline, and my pretotype's documentation. The Last Light pretotype was built with assistance from OpenAI's Codex.
