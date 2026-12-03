# INF2573H Logbook

## Week 5 - Design Spikes, Prioritization, and Building The Last Train Pretotype

### Part 1: Lecture Notes

**Source:** *INF2573H Week 05 Slides*, Majid Behboudi and Mazi Javidiani, October 8, 2026. Page references refer to the lecture PDF.

Kent Beck's spike is a short investigation of an uncertainty that blocks a decision. The design version starts with one risky assumption, names an observation that would disprove it, and builds the smallest probe that could produce that observation. Savoia distinguishes a test of demand from a test of whether the technology runs. When a live model is involved, the probe should also expose how the product behaves when the model fails. (pp. 2–13)

Prioritization frameworks make trade-offs visible. RICE rewards low effort, while Meadows' leverage points ask whether a change affects the system's underlying goal. Camuffo et al.'s research on hypothesis testing gives a reason to write down what would make us abandon a bet before we see the results. (pp. 15–17)

#### Lecture reflection

I could make a bot finish all three chapters of my game and still learn very little about the moment I cared about. The interesting part happens between a player reading a private clue and the group casting a vote. Does anyone ask a friend what they saw? Beck's spike helped me narrow what to watch. If friends repeatedly vote without exchanging clues, that would count against my design, even if the server handles every vote exactly as intended.

### Part 2: Building The Last Train

Our group revisited the interviews and identified three priorities for bringing friends closer through play. We wanted players to talk, feel involved in the story, and each have a reason to participate. We also investigated the effort and running cost of an external AI API. Paying for a fresh story every round would only make sense if that variation helped the people sitting together.

I built [The Last Train](../Pretotypes/the-last-train) in my repository, extending our group's prototype and keeping its Classic mode. Three to six friends join on their phones. Each holds different clues about the train and a private wish they can choose to reveal. Before each team vote, the game sets aside time for face-to-face discussion. I used a fixed script so I could examine the effect of distributing information without paying for generation or changing the story between runs.

The rule tests and simulated games check that actions, votes, resources, and endings work together. My next test would use a real group. I'd record who offers a clue, who gets asked for one, and which votes go ahead in silence. A whole table can look engaged while one player makes every decision. That distinction matters for our North Star.

**AI-use disclosure:** I used Anthropic's Claude to summarize the Week 5 lecture slides and draft this entry from my account of the week's group discussion and my pretotype's documentation. The pretotype itself was implemented and tested with assistance from OpenAI's Codex, as noted in its README.
