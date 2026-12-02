# INF2573H Logbook

## Week 10 - AI Evals, a Guest Talk on Post-Training, and Adding Generative Portraits

### Part 1: Lecture Notes

**Sources:** *How do you evaluate a black box?*, Week 10 lecture slides, Majid Behboudi and Mazi Javidiani; and the guest lecture slides by Eugene Cho (Member of Technical Staff, Cohere). Page references refer to the respective PDFs.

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

#### Guest lecture: Eugene Cho, Cohere

Eugene Cho works on language model post-training and coding agents at Cohere, a Canadian foundational AI lab founded in 2019. He described his path from a first-year UofT computer science student to a data annotation job found through a hackathon, then to building tools for annotators, an internship on Cohere's synthetic data team, and a full-time role working on reinforcement learning. (pp. 2-12)

He explained that a large language model generates the most probable next token, one step at a time, with the prompt included in the input at every step (autoregressive decoding). Because code is also text, models can call functions, known as **tools**. Tools help with tasks models struggle with, such as exact arithmetic, and give access to information outside their training data, such as a user's recent emails. (pp. 13-17)

Post-training teaches a model to use its knowledge and tools effectively. He noted that most of the work of training models is data and infrastructure rather than algorithms, and that capabilities are mainly advanced through **reinforcement learning**: define a set of tasks (an "RL environment"), let the agent attempt them, grade the results, reinforce behaviours that earn higher rewards, and repeat. (pp. 18-19)

This connects closely to the main lecture: grading outputs against criteria is the core of both product evals and reinforcement learning, and in both cases the quality of the result depends on how well "good" has been defined.

### Part 2: My Work and Project Reflections

#### Group discussion: where AI fits, and evals for the final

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

#### What we built (lucid branch, November 17-22)

Our group's commits on the `claude/lucid-heisenberg-cgg0ll` branch during this period, made with the help of Claude Code, show how these discussions turned into changes:

- **Generative portraits (Nov 17).** The join screen now asks each player for a name and a short description of what they look like. "Draw me" sends the description to an image model (FLUX.1 schnell on Cloudflare Workers AI), and the result is redrawn as ink on old paper and shown on the TV lobby as each guest joins. Each player can draw up to three times, and a word filter on both the phone and the server keeps rude descriptions off the TV. If the service is unavailable, out of its free allowance, or slow, the phone uses the closest pre-drawn portrait instead.
- **Logging portraits for evals (Nov 20).** Each drawing, or failed attempt, is now sent to PostHog's AI observability as a generation record with the prompt, the picture, latency, any error, and a prompt version, so it can be scored in PostHog's Evaluations tab.
- **Portrait prompt v2 (Nov 20).** The prompt was revised to put the player's description first, require every described feature to appear, let the player's clothes override the default style, and match the avatar style from our Figma file. The prompt version was set to v2 so that the two versions can be compared.
- **No dead ends when drawings run out (Nov 20).** The three-drawing limit was enforced in the database, but the phone's own count reset on reload, so the button kept failing. The server now answers with a fallback, and the phone keeps its current portrait or uses a pre-drawn one and greys out the button.
- **Trapped Below, a second story (Nov 17).** A co-operative submarine story with a saboteur, paired repairs, all-hands emergencies using phone sensors, meetings, and a vote. It was designed around "one place to look": idle phones go dark and point players to the TV, while phones that need attention chime and glow.
- **Marlowe Manor onboarding (Nov 19).** A short narrated intro on the TV, then an optional practice round for players who have not played before, plus a guest book that each player signs on their phone before the night begins.
- **Where-to-look cues (Nov 19).** Across the game, the TV names the players who should check their phones, and phones show "Eyes on the TV" when they are not needed and flash "Your move" (with a short vibration on Android) when they are.
- **Analytics restructure (Nov 22).** PostHog events were split into game-wide events shared by all stories and story-specific events, so the stories can be compared.

The onboarding and where-to-look changes respond directly to our midterm feedback about players not knowing whether to look at the phone or the TV, and about adding vibration and clearer instructions on the phone.

#### Connecting our work to evals

The portrait feature is the first place where our game depends on a model's output, so it is where the lecture applies most directly.

- **Traces.** Sending each generation to PostHog with its prompt, output, latency, error, and prompt version is a form of trace logging. It follows the lecture's point that we cannot evaluate what we did not record.
- **Hill-climbing.** Tagging the prompt as v1 or v2 makes it possible to change one thing and compare results, rather than judging the new prompt from a few examples.
- **Edge-case handling.** The fallback to pre-drawn portraits and the "out of drawings" response are designed for the cases where the model is unavailable or limits are reached, so a player is never stuck. In Week 6 terms, this is a failstate the system handles, rather than a silent failure.
- **Pass^k rather than a demo.** In a party game every player gets a portrait, so the experience depends on most portraits in a session being acceptable, not on one good example. This is closer to pass^k than pass@k.

The logging is in place, but we have not yet written an eval rubric or reviewed a set of traces. As a starting point for the final presentation, I would propose rubric lines such as the following. These are my suggestions, not criteria the group has agreed on:

- The portrait shows every feature the player described (pass or fail).
- The portrait matches our ink-on-paper avatar style (pass or fail).
- The portrait contains nothing offensive or unflattering that the player did not ask for (pass or fail).
- A portrait, either generated or pre-drawn, appears within a reasonable time, so no player waits on a blank screen.

Following the lecture, these should be tested first by reading real traces together and calibrating our labels, before relying on an automated grader.

#### Questions and next steps

- Review a set of real portrait traces as a team, label them pass or fail, and turn the patterns into a rubric.
- Compare prompt v1 and v2 using the logged traces rather than impressions.
- Decide whether to expand generative features, for example a reacting narrator or player-generated themes, given the professor's warning that this will be hard.
- Prepare an evals section for the final presentation, including criteria, rubrics, and what our traces show.
- Consider customer support and a pricing model, as listed in our discussion notes.

**AI-use disclosure:** I used Anthropic's Claude to summarize the Week 10 lecture and guest lecture slides, to review our group branch's commit history for November 17 to 22, and to draft this entry from those materials and our group discussion notes. The commits described were made with the help of Claude Code.
