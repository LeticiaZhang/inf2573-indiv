# INF2573H Logbook

## Week 10 - Agentic AI in Regulated Settings, Onboarding Design, and Testing Trapped Below

### Part 1: Lecture Notes

**Source:** Guest lecture by Amin Bagheri (Director, Data Strategy & Governance), "How to launch agentic systems in highly regulated systems (banking)." These notes are based on my own notes from the talk.

#### Guest lecture notes

In banking, Bagheri described a division of work in which AI prepares evidence, flags gaps, and proposes a draft. The authorized person checks the sources, weighs uncertainty, and can challenge, pause, or escalate the decision. A mandatory approval step only gives someone meaningful control if the evidence is accessible under their actual workload.

The speaker distinguished predictable operations, such as scripted calculations, from tasks that require interpretation. This extends our control map from Week 4 and Amershi et al.'s guidance on communicating limits. At each step, ask what the system can check and what decision belongs to a person.

#### Lecture reflection

The guessing game gave me a small example of the distinction Bagheri described. A player could tap any answer and succeed. The screen recorded an action, but it couldn't tell us whether the partners had exchanged information. I would use a fixed rule to check whether their answers match and leave it to the pair to work out the answer together. In a playtest, I would watch that conversation before treating a completed puzzle as evidence that the mechanic worked.

### Part 2: Teaching players where to look

I compared onboarding in *Arknights*, *Clash Royale*, *CapCut*, and *Affinity*. Each drew attention to one control and asked the newcomer to use it. We chose a short TV introduction followed by optional spotlight practice on the phone for *Murder at Marlowe Manor*. I shortened practice to six one-line steps, about 30 seconds in total. New players open an envelope, cut a wire, and vote on mock screens. Returning players can skip ahead.

I also added the guest book. Players sign on their phones, and their signatures appear beside their portraits on the TV. It doubles as a ready check, with a host option to close the book. To address midpoint feedback, the team added “Eyes on the TV,” a “Your move” phone cue, and a short vibration on Android. Using text alongside vibration matters when people have different devices or miss one signal.

### What testing uncovered

In *Trapped Below*, players struggled with small text, instructions split across phones, and transitions back from the TV. Some could complete a paired puzzle alone. The guessing game accepted any tap, and the wire puzzle let a player act on their own favourite colour. A three-player session had no saboteur. Testers also reported number-entry, colour, and audio problems, and raised the risk of inappropriate AI portraits.

My onboarding work addressed confusion at the start of *Marlowe Manor*. The submarine test showed why clearer instructions alone would leave a deeper problem intact. I would first revise one paired puzzle so each partner holds information the other needs, then test whether they exchange it without prompting. I would also check the three-player role assignment and add inappropriate portraits to our eval cases. For the business model the professor requested, we still need to explain what a group gains over an existing party game and whether that value could cover the cost of supporting a session.

**AI-use disclosure:** I used Anthropic's Claude to organize my guest lecture notes and our Trapped Below testing feedback, and to draft this entry from my account of the week's work. The onboarding, guest book, and where-to-look features were implemented with the help of Claude Code.
