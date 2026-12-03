# INF2573H Logbook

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

### Part 2: My Work and Project Reflections

#### Researching onboarding

This week I focused on the game's **onboarding**. I looked at how several mobile games and apps introduce new users, including the mobile games *Arknights* and *Clash Royale*, and software such as *CapCut* and *Affinity*. A common approach across these examples is to guide new users one step at a time, drawing attention to one part of the interface and having them carry out the action themselves, rather than explaining everything at once.

Based on this research, we chose an onboarding format of an **opening intro followed by spotlight-style, step-by-step guidance**. For Murder at Marlowe Manor, this works as follows:

- **Opening intro on the TV.** Four short beats, read by the narrator, explain the situation: the dinner, the murder, how players' answers become the clues, and how to catch the murderer. Meanwhile, phones show "Eyes on the TV." The intro can be skipped or advanced with a Next button.
- **"Have you played before?"** Each phone then asks this question. Players who have played go straight to the game.
- **Spotlight practice round.** New players go through one practice round on mock screens. A spotlight highlights one part of the screen at a time, with a speech box explaining what to do there. Players must open their envelope, cut the right wire, and cast a vote themselves, and they can skip at any step.
- **Tightening the practice round.** After a first version, I shortened the practice round to six steps of one line each, taking about 30 seconds. The choice screen now says clearly that it is a practice round and offers "I know how to play," and the instruction for each step appears as a large red tag right next to the spotlight.

The step-by-step format responds to our earlier feedback that players did not always know what to do at each step. Asking players to perform each action, rather than only reading about it, is meant to help them learn by doing.

#### The guest book

I also added a **guest book** to Marlowe Manor. When the group enters the manor, a visitors' book opens on the TV in the game's pen-and-ink style. Each player signs on their phone using a signature pad, and their signature is written into the book beside their portrait as they sign. When everyone has signed, the book closes and is sealed with wax, and the intro begins.

The guest book has two purposes. It acts as a **ready check**, since the game starts only when everyone has signed (or the host closes the book), and it works as an **opening animation** that sets the atmosphere of the dinner party. Signing in is also a small shared moment at the start, before the game begins, which fits our aim of bringing friends together.

#### Where-to-look cues

Because the game uses two screens at once, a shared TV and each player's phone, we added cues showing which screen players should look at:

- The TV names the players who should check their phones and says what to do there.
- Phones show an "Eyes on the TV" bar when they are not needed.
- When a phone needs attention, it flashes "Your move," with a short vibration on Android.

This responds directly to our midterm feedback, where reviewers saw confusion about whether to look at the phone or the TV, and suggested moving clearer instructions to the phone and adding vibration. The cues are meant to improve the game's **usability**: players should spend less effort figuring out the interface and more time playing and talking with each other.

#### Testing Trapped Below

This week we focused on testing **Trapped Below**, the second game we had just added, and recorded the feedback in our shared document. The main themes were:

- **Instructions and onboarding.** Having only half of the instructions on each phone was confusing, text on the phone was too small, and instructions were easier to follow when broken down into steps (what is being asked, what to do). There was still no visual prompt telling players to look back at their phones. Testers suggested adding onboarding to the murder mystery and to the AI avatar step.
- **Mini-games.** Several puzzles were unclear or did not work as intended. In the guessing game, a player could tap anything and succeed, since the other player's screen only showed the question and the answer could not be checked. In the wire-cutting game, a player just cut their own favourite colour. It was not obvious that the pipe puzzle needed the phone, the oxygen bay game did not make sense, and the Morse code puzzle might be too hard and should make phones vibrate.
- **Story and roles.** The story should be woven more into Trapped Below. In a three-player game, nobody was the saboteur, and one suggestion was for the saboteur to appear later in the game.
- **Bugs and polish.** Players could not backspace when entering numbers, two of the colours did not appear, the mute button should silence both narrator and music, the volume slider did not work, and some screens still used the murder mystery's style.
- **AI avatars.** The avatar generator should avoid gore or anything inappropriate, and could be given a library of our existing avatars as a reference.

The professor also gave feedback during this session:

- **Prompts and evals.** For evals, ask Claude which parts of the prompt the model is ignoring and how to improve it. Pay close attention to the prompt's structure, since information at the top of a prompt carries more weight than information at the bottom, and tell the model explicitly not to hallucinate and why it matters. Both the prompt and the model are things we can experiment with, and the choice of model makes a large difference; Gemini may offer a free model.
- **Business model.** We should present a business model framework explaining how we arrived at our product, state what is not great about competitors to show our value, and answer whether the product can make money.

#### Reflecting on the testing and the talk

Many of the testing notes point to the same issue our onboarding work tries to solve: players need to know where to look and what to do at each step. The Trapped Below notes show that this has to be designed for every mini-game, not just at the start of the game.

The feedback on the mini-games also connects to the guest lecture. Several puzzles could be "passed" without real interaction, for example tapping anything in the guessing game or cutting any wire. If a mechanic can be completed without partners checking each other's information, it does not create the conversation our North Star depends on. Like the speaker's point about keeping human authority over decisions, our mini-games should make the players' own judgment and communication necessary, rather than letting the system accept any input.

The note about inappropriate avatars is a hard failure in the Week 9 sense: an output that breaks the product's promise. Together with the professor's advice on prompt structure, it gives us a concrete starting point for improving the avatar prompt and for the evals we need in the final presentation.

#### Questions and next steps

- Rework the Trapped Below mini-games so that each one requires partners to share and check information.
- Make sure there is always a saboteur, and decide whether the saboteur should be revealed later.
- Add clearer, step-by-step phone instructions and where-to-look cues to Trapped Below.
- Fix the bugs found in testing, including number entry, missing colours, mute, and volume.
- Update the avatar prompt to block inappropriate content, and test its structure using the professor's suggestions.
- Prepare a business model framework, including a comparison with competitors, for the final presentation.

**AI-use disclosure:** I used Anthropic's Claude to organize my guest lecture notes and our Trapped Below testing feedback, and to draft this entry from my account of the week's work. The onboarding, guest book, and where-to-look features were implemented with the help of Claude Code.
