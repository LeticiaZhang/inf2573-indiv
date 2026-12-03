# INF2573H Logbook

## Week 9 - AI Evals, a Guest Talk on Post-Training, and Adding Generative Portraits

### Part 1: Lecture Notes

**Sources:** *How do you evaluate a black box?*, Week 9 lecture slides, Majid Behboudi and Mazi Javidiani; and the guest lecture slides by Eugene Cho (Member of Technical Staff, Cohere). Page references refer to the respective PDFs.

#### Lecture notes on evaluating AI

A repeatable eval needs an input, a definition of success, and a grader. The Anthropic reading distinguishes success at least once in several attempts (pass@k) from success on every attempt (pass^k). Husain's advice to inspect traces first gives the team a practical starting point. Read the prompt and output together, label failures, and turn recurring problems into criteria people can apply consistently. Compare prompt versions on the same cases, then check whether those criteria still reflect what people experience in use. (Main lecture, pp. 6–17, 19–29)

#### Lecture reflection

A lobby full of portraits makes reliability feel different from choosing the nicest image for a slide. One guest might use all three redraws while everyone else is ready. Our decision to log failed attempts as well as finished pictures matters because that guest can disappear from a gallery of successful outputs. I would score whether each requested feature survives and record when a fallback was used. Those measures answer different questions about recognition and whether the group can start playing.

#### Guest lecture notes on post-training

Eugene Cho described how tools let a language model use information and functions outside its training. Post-training involves designing tasks, collecting examples, and grading attempts. In reinforcement learning, the reward influences which behaviours get reinforced. The work of defining and checking a good result carries through from model training to product evaluation. (Guest lecture, pp. 13–19)

#### Guest lecture reflection

Cho's account made me look again at our instruction to match the game's pen-and-ink style. If I judged every portrait on style alone, I could reward the same attractive drawing over and over, even when it leaves out the glasses or clothing someone described. The revised prompt puts the player's description first. To find out whether that choice helps, I would score resemblance to the description separately from artistic consistency and compare both versions on the same inputs.

### Part 2: Choosing a manageable generative feature

I took part in our discussion about where AI belonged. We considered a responsive narrator, new story settings, and troubleshooting support. We agreed to start with portraits. Each player could describe themselves, and the result would appear in a visual style we already had. The implementation was a group effort.

The team added “Draw me” to the join screen using FLUX.1 schnell on Cloudflare Workers AI. Players get up to three attempts. A pre-drawn portrait covers delays or exhausted service allowances. We also addressed a reload bug that made the phone offer redraws after the database limit had been reached. PostHog records the prompt, image, latency, errors, and prompt version. Those records make a comparison possible. We hadn't yet established that v2 performed better.

The team also added *Trapped Below*, a submarine story that cues players when their phones need attention, and separated shared analytics from story-specific events. For the final, I would review portrait failures alongside the cost of repeated draws and the privacy implications of retaining appearance descriptions. A cheap generation can still cost the whole group time, and scoring a portrait doesn't require keeping its source description indefinitely.

**AI-use disclosure:** I used Anthropic's Claude to summarize the Week 9 lecture and guest lecture slides, to review our group's commit history for the week, and to draft this entry from those materials and our group discussion notes. The commits described were made with the help of Claude Code.
