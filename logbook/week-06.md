# INF2573H Logbook

## Week 6 - The Vertical Slice, Designing for AI Errors, and Settling Our Murder Mystery Mechanics

### Part 1: Lecture Notes

**Source:** *INF2573H Week 06 Slides*, Majid Behboudi and Mazi Javidiani, October 15, 2026. Page references refer to the lecture PDF.

A vertical slice follows one real task from the user's first action through a model call to an outcome they can use. Amershi et al.'s *Guidelines for Human-AI Interaction* address four moments: first use, routine use, an error, and change over time. G2 asks us to communicate limits. G8 and G9 support dismissal and correction, and G10 narrows the service when the system is unsure. (pp. 3–12)

Google PAIR describes context errors in which a system carries out a task but misreads the person's situation. A plausible mistake can pass unnoticed. Bainbridge's *Ironies of Automation* raises a related question about who must exercise judgment when automation reaches its limit. Both matter when an AI output about one person becomes visible to others. (pp. 13–19, 22–25)

#### Lecture reflection

If our game turned a friend's answer into an embarrassing clue, the person best placed to catch the mistake would also have the most to lose by correcting it in public. Bainbridge made me question when we ask someone to intervene. For our fun-fact mechanic, I would try a private preview with an option to edit or pass before the clue reaches a partner. That would let us test whether correcting the game feels socially possible as well as technically easy.

### Part 2: From individual mysteries to a shared mechanic

Our team explored two murder mysteries. *Murder at Blackwood House* asked six players to solve a fixed case over fifteen rounds. *The Gathering* let two to six guests choose a connection to the host and decide what to reveal. Both used private phone clues and a shared display.

My pretotype, **Last Light**, explored who controls a clue once it reaches a phone. I gave players complementary records and let each person decide whether to publish theirs to the shared board. Rotating 20-second speaking turns included a pass option. Fictional identities gave quieter players a way to contribute without disclosing a personal experience. The six-round game used scripted content. Bot simulations checked the rules, leaving timing and social pressure for a human playtest.

After comparing pretotypes, we chose lighter deduction. Players would supply fun facts, work in pairs, and each receive half a clue. The split gave partners a concrete reason to talk. It also changed the stakes of sharing because clues could now describe real people.

We hadn't chosen between templates and AI-generated clues or built a live model call. If we try generation, I would test G8 and G9 with a clue its subject wants to withdraw, and G10 with an answer too ambiguous to use. A prewritten fallback could keep the pair playing without asking someone to explain a private answer.

**AI-use disclosure:** I used Anthropic's Claude to summarize the Week 6 lecture slides and draft this entry from my account of the week's group work, our murder mystery outline, and my pretotype's documentation. The Last Light pretotype was built with assistance from OpenAI's Codex.
