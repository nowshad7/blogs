# Be a Top 10% Engineer in the AI Era?
---

Let me tell you about two engineers who joined the same company on the same day.

Same college. Same GPA. Same tech stack. Same salary.

Three years later, one of them is being flown to conferences to give talks. The other is wondering why they keep getting passed over for senior. They write roughly the same amount of code. They both use AI tools. They both show up on time.

So what happened?

By the end of this article, you will know exactly what happened — and more importantly, you will know which one you are becoming right now.

But we are not starting there.

We are starting with the thing everyone gets wrong.

---

# Part 1: The Lie You Were Told About Being a Good Engineer

Here is the lie: *"Learn to code and you will always have a job."*

For two decades, that was basically true. Companies were desperate for people who could translate human requirements into working software. The skill was rare. The demand was high. Life was good.

Then something quietly changed.

AI can now generate a working API endpoint in 10 seconds. A full React component in 30. An entire database schema with migrations in under 2 minutes. And it does not ask for equity.

So the engineers who built their entire identity around *"I am the person who writes the code"* woke up one morning and realized the thing they spent years mastering just got... cheaper.

**Q: Okay, so am I cooked? Is everyone cooked?**

Not even close. But here is the critical distinction:

AI made *code* cheap. It did not make *judgment* cheap. It did not make *systems thinking* cheap. It did not make *knowing what to build* cheap.

In fact — and this is the part nobody talks about — those skills just became *more* valuable because the people who only had the code-writing skill just got commoditized.

The floor got raised. Which means the ceiling is now higher than it has ever been.

**Q: So what is this article actually going to tell me?**

It is going to tell you the exact skills that separate the engineers who are thriving right now from the ones quietly panicking. It is going to give you a roadmap with real resources and real timelines.

And it is going to tell you the story of what separates those two engineers from the beginning of this article.

But first — we need to talk about the skill that quietly runs underneath everything else. The one most engineers skip because it feels "too theoretical."

It is also the one that, once you have it, makes everything else click into place.

---

> **⚡ Coming up in Part 2:** The reason senior engineers can walk into any codebase, any company, any tech stack — and within a week, know exactly where the bodies are buried. It is not experience. It is one specific mental model that almost nobody teaches explicitly.

---

# Part 2: The Mental Model That Changes Everything

There is a reason some engineers look at a system diagram and immediately say "this is going to be a nightmare when the payment service goes down" — while everyone else nods along thinking it looks fine.

It is not intuition. It is not years of experience (though that helps). It is the ability to think in **failure modes**.

The top 10% do not see a system as a collection of services that *work*. They see a collection of assumptions that *will eventually be violated*.

- "This assumes the database responds in under 100ms. What happens when it does not?"
- "This assumes requests arrive one at a time. What happens with 500 concurrent users?"
- "This assumes the third-party API never returns a 500. Check the SLA on that."

**Q: How do I develop this kind of thinking?**

You study systems design. Not as interview prep. As a *lens*.

The canonical resource is *Designing Data-Intensive Applications* by Martin Kleppmann. It is the closest thing the industry has to a bible, and most engineers have heard of it and quietly never finished it. The ones who did finish it think differently about every system they touch.

The patterns you need burned into your brain:
- **CAP theorem** — not the definition, but the *intuition*. Every distributed system is making a choice about what to sacrifice when a network partition happens.
- **CQRS and Event Sourcing** — separating reads from writes, storing events instead of state. Sounds fancy. Once you see the problems it solves, you cannot unsee it.
- **Circuit Breakers and Backpressure** — the mechanisms that prevent one slow service from taking down everything else.
- **Idempotency** — making sure that running something twice produces the same result as running it once. Sounds simple. Turns out, entire payment systems collapse because this was not thought about carefully.

**Q: This feels abstract. How do I actually practice this?**

Once a week, pick any system you use — Uber, Twitter, your company's checkout flow — and spend one hour asking: "How would I build this? What would break first?" Draw it out. Write the failure modes. No grades. No wrong answers. Just the habit of thinking architecturally.

The engineers who do this consistently for six months develop a way of seeing that looks, to everyone else, like magic.

But here is the thing. You can understand all of this and still be mediocre.

Because knowing how systems work is only half of the problem. The other half — the half that is getting scarier by the month — is knowing what to do when the system is *generating your code for you*.

---

> **⚡ Coming up in Part 3:** The subtle danger hiding inside every AI code block you have ever merged. And the six-question checklist that the best engineers run before they approve anything AI-generated. (One of those questions has prevented more production incidents than I can count. I will tell you which one.)

---

# Part 3: The Silent Bug Factory in Your Workflow

Be honest with yourself for a second.

When AI generates code and it *looks* right and the tests *pass* — do you read every line carefully? Or do you do a quick scan, feel a comfortable sense of "yeah that looks fine," and hit merge?

If you said the second one, you are not lazy. You are human. The code looks clean. It is well-formatted. It has helpful variable names. Your brain pattern-matches "well-formatted code" to "correct code."

Here is the problem: AI is *extremely* good at formatting bad code beautifully.

**Q: What kinds of bugs does AI actually produce?**

The ones that are hardest to catch. Not syntax errors — those your tests will catch. The ones that hide in logic, in timing, in edge cases, and in security assumptions.

| What AI Gets Wrong | Why You Will Not Notice Until Prod |
|---|---|
| SQL injection via string concatenation | The code works perfectly in tests with clean input |
| Race conditions | Never appears locally. Appears constantly at scale. |
| Swallowed exceptions | `catch (e) {}` — silent failure that looks like success |
| Null/empty edge cases | Your test data is never as chaotic as real users |
| O(n²) hiding in clean loops | Fast in staging with 100 rows. Catastrophic at 1M. |
| JWT "algorithm: none" vulnerability | Valid token. Zero security. |

**Q: So what do I actually do about this?**

You develop a reflex. Every AI code review, you run through six questions before approving:

1. **What happens if the input is null, empty, or malformed?**
2. **What happens if the external service this calls is down or responds slowly?**
3. **What if two requests hit this function simultaneously?**
4. **What is the worst-case performance as data grows?**
5. **Is anything sensitive — tokens, passwords, PII — being logged anywhere?**
6. **What happens if this runs twice?**

Question six is the one. "What happens if this runs twice?" catches more bugs than the other five combined. Payments charged twice. Emails sent twice. Records duplicated. State corrupted.

Most AI-generated code is not idempotent unless you specifically ask for it. Now you know to ask.

**Q: Is the answer to just not trust AI?**

The answer is to be a *calibrated* skeptic. Use AI aggressively for speed. Verify aggressively for correctness. The engineers who are winning right now are the ones who have figured out how to move fast *and* catch what AI misses.

But here is the twist: catching AI bugs is the defensive game. The offensive game — the one where you actually pull ahead — is using AI as a *force multiplier* in a way that most engineers have not figured out yet.

And that requires understanding something called the *collaborative prompt*, which almost nobody is doing correctly.

---

> **⚡ Coming up in Part 4:** Why most engineers use AI like a vending machine — and what happens when you use it like a sparring partner instead. Plus: the one question you should ask AI after every code generation that instantly improves output quality. It sounds almost too simple. It works embarrassingly well.

---

# Part 4: You Are Using AI Wrong. Here Is What Right Looks Like.

The average engineer's AI workflow:

1. Describe the feature vaguely
2. Get code
3. Code looks okay
4. Ship it
5. See Part 3

The top 10% engineer's AI workflow:

1. Provide rich context: language, framework, constraints, what has already been tried, what the failure modes cannot be
2. Get code
3. Ask: *"What edge cases did you not handle in this implementation?"*
4. Ask: *"What would a security review of this code flag?"*
5. Ask: *"Write tests for this. Include cases that would break it."*
6. Read the tests. The tests reveal every assumption the AI made.
7. Fix what the tests exposed.
8. Ship it.

**Q: Is that not just slower?**

For a single feature, yes, slightly. For a production system you will maintain for three years? It is dramatically faster, because you are not spending that time on incident calls at 2am six months from now.

**Q: What is the single highest-leverage change to how I prompt?**

Ask AI: *"What are the failure modes of this approach?"*

Most engineers ask AI to build things. Almost nobody asks it to break things. But AI is quite good at adversarial thinking when you direct it there. It will tell you about the race condition. It will tell you the security assumption it is making. It will tell you the scenario where this falls over.

Ask it to be your skeptic. It will.

**Q: What about agents? Everyone keeps talking about agents.**

Agents are AI that *acts*, not just *responds*. They can call your APIs, read files, run queries, and chain steps together. They are the next layer of leverage after prompting.

The engineers who are building agentic workflows right now — automating code review, automating documentation, automating incident response runbooks — are going to look like wizards in two years to everyone who waited.

You do not need to become an AI researcher to use agents. You need to pick a real problem in your work that takes you 2 hours per week. Build a small agent that solves it. Learn by doing.

Resources to start: Anthropic's prompt engineering documentation, LangChain or LlamaIndex for orchestration, and the mindset that *building something small and real* teaches more than 20 hours of tutorials.

Now. You have the AI skills. You have the systems design foundation. You can review code critically.

But there is still a scenario where all of this fails you.

It is 2am. Something is broken. You have incomplete information, four different services behaving strangely, and a CEO who is about to send an email. And you cannot figure out where the actual problem is.

This is where most engineers freeze. And this is where the top 10% feel, strangely, at home.

---

> **⚡ Coming up in Part 5:** The detective skill that makes some engineers unnervingly calm in production incidents — while everyone else spirals. It is called observability, and once you understand what it actually means (not the tool, the *philosophy*), you will never build a system without it again.

---

# Part 5: The Detective Skill Nobody Teaches in Bootcamp

Here is a question: if something breaks in your production system right now, how long does it take you to know *exactly* which line of code, in which service, under which conditions, caused the problem?

For most systems built without observability in mind: hours, sometimes days, sometimes never.

For systems built by engineers who understand observability: minutes.

**Q: What is observability? Like, actually?**

Here is the philosophy in one sentence: your system should be built so you can ask *any* question about what it is doing — without shipping new code.

It sounds obvious. Most systems are built the opposite way. Something breaks, you add a log line, deploy, wait for it to happen again, read the log. That cycle, in production, can take days.

Observability means having enough signal already flowing that when something breaks, you can query your way to the answer.

**Q: What does that look like in practice?**

Three pillars:

**Structured logging** — not `console.log("something went wrong")` but JSON with consistent fields. A `request_id` that follows the same user's request through every service it touches. When you search "request_id: abc-123" you see the entire journey.

**Distributed tracing** — a waterfall diagram that shows every call your system made to handle one request. Which database query was slow? Which downstream API took 800ms? The trace tells you. Without it, you are guessing.

**Alerting on symptoms, not causes** — alert when *users are experiencing errors*. Monitor CPU, memory, queue depth. Do not page someone at 3am because CPU hit 70%. Page them because error rates crossed 10%.

**Q: Is this just about tooling?**

No. That is the mistake. Engineers buy Datadog or Grafana or Honeycomb and think they have observability. They do not. They have *tools*.

Observability is a habit of building systems with visibility baked in from day one. It is thinking "how will I debug this in production?" while you are writing the code, not after it breaks.

The book that will reframe how you think about this permanently: *Observability Engineering* by Charity Majors. Read it while actually instrumenting something. Theory without practice here is just expensive guessing.

You can now design systems, review AI code critically, use AI as a force multiplier, and debug production like a detective.

You are in the top 10%.

To get to the top 10%, you need the two skills that almost no one in engineering talks about. Not because they are secret — but because they are embarrassing to admit matter.

---

> **⚡ Coming up in Part 6:** The two skills that feel "soft" but are actually the highest-leverage moves in a senior engineer's entire career. One of them will directly determine whether your architectural decisions get implemented — or quietly ignored. The other one made a single engineer worth more to their organization than a team of six.

---

# Part 6: The Two "Embarrassing" Skills That Actually Make You Elite

Nobody goes to engineering school to learn these. Nobody brags about these at meetups. But quietly, the engineers who have mastered them are the most influential people in every room they walk into.

## Skill One: Communication

**Q: Are you seriously about to tell me to "communicate better"?**

I am about to tell you that the engineer who can write a clear design document that aligns five teams without a single meeting is worth more to their organization than three fast coders.

Not because they write more code. Because they *prevent the wrong code from getting written*.

Think about the last time a project got halfway through development and then someone realized "wait, we already have a service that does this" or "the PM actually wanted something different." Every line of code written after that discovery was waste.

A good design doc — one page, written before a single line of code — kills that waste entirely. Problem statement. Constraints. Proposed solution. Alternatives considered. Trade-offs. Recommendation.

That document, circulated before building starts, earns more hours back than almost any other single engineering habit.

**Q: What else does communication do for me?**

Post-mortems. When production breaks and you write a clear, blameless, structural post-mortem — what happened, what the impact was, what failed in the system, what changes prevent recurrence — you build a kind of trust with leadership that is almost impossible to build any other way.

Nothing signals "this person understands systems deeply" faster than a well-written post-mortem. It demonstrates that you learned from the failure and that the system is safer because of it.

Code comments. Comment *why*, not *what*. The code already says what it does. The comment should say: *"This looks wrong but it is correct because the upstream vendor returns timestamps in their local timezone but labels them UTC. Yes, we filed a ticket in 2023."*

That comment saves the next engineer (probably you, in six months) three hours of confusion.

## Skill Two: Product Thinking

**Q: I'm an engineer. Why do I need to think like a PM?**

You do not need to think like a PM. You need to know when the technically perfect implementation is solving the wrong problem.

The engineers who get the most trust, the most interesting projects, and the fastest promotions are the ones who can walk into a sprint planning meeting and say: "Before we scope this, can we look at whether users actually need this? Here is the data from our last three similar features."

That is not being a PM. That is being a *partner* rather than a *contractor*.

**Q: How do I develop product intuition?**

Watch users use the product. Read support tickets. Sit in on one sales call. The humility of seeing your code in the hands of a real person struggling with something you thought was obvious recalibrates your priorities faster than any document.

Ask "why" before "how." Every feature request has a problem behind it. The feature is one solution to that problem. Often not the best one.

Learn to say no gracefully. Not "we can't do that." Instead: "Here is what we gain with that approach, here is what we lose, and here is an alternative that gets you 80% of the value with 20% of the complexity."

That sentence, said well, in the right moment, is worth ten thousand lines of code.

You now have everything you need to be top 10%. Almost.

There is one thing left. The roadmap. The actual sequence of what to do, in what order, for the next twelve months. Because having six important skills to develop is paralyzing if you do not know where to start.

And there is one more thing — a question about those two engineers from the very beginning. You probably guessed what separated them by now.

But the answer is a little different than you expect.

---

> **⚡ Coming up in Part 7 (The Final Part):** The exact 12-month roadmap. Month by month. What to read, what to build, what to practice. And the answer to what actually separated those two engineers from the opening — which, it turns out, has nothing to do with intelligence, talent, or working harder.

---

# Part 7: The Roadmap, The Answer, and The Only Thing That Actually Matters

First — the roadmap. Then — the answer.

## The 12-Month Plan (For People With Jobs and Lives)

The goal is not to study full-time. The goal is **70 minutes per day, 5 days per week**.

30 minutes reading something technical.
30 minutes building or debugging something.
10 minutes writing a reflection, a design note, anything.

That is it. That compounds into something extraordinary if you do not stop.

### Months 1–3: The Foundation
- **Read** Kleppmann Chapters 1–6 (data models, storage, replication, partitioning)
- **Practice** Neetcode Blind 75 — one problem per day, written before typed
- **Learn** one OS/networking concept per week from *Operating Systems: Three Easy Pieces* (free online)
- **Habit** — write a 5-minute post-mortem every time something breaks at work, just for yourself

### Months 4–6: Systems and Security
- **Finish** Kleppmann — especially Chapters 8 and 9. These are the hardest ones. They are also where the real understanding lives.
- **Complete** PortSwigger SQL injection + authentication labs. Free. Hands-on. Genuinely eye-opening.
- **Deploy** a toy project to Kubernetes. The friction of doing it yourself teaches more than any tutorial.
- **Practice** one hour of system design per week with a timer.

### Months 7–9: AI and Observability
- **Build** a small agent with real tool use that solves a problem you actually have
- **Instrument** a service end-to-end: structured logs, distributed tracing, dashboards, alerts
- **Audit** one AI-generated code block per week using the six-question checklist

### Months 10–12: Communicate and Lead
- **Write** one technical design doc per month — real or hypothetical
- **Publish** one technical blog post per month. This feels uncomfortable. Do it anyway. The clarity you gain from writing publicly about a topic is not achievable any other way.
- **Mentor** someone. The fastest way to discover gaps in your own knowledge is to try to teach the subject to someone else.

## The Reading List (Short Version)

| Book | One-Line Reason to Read It |
|---|---|
| *Designing Data-Intensive Applications* — Kleppmann | Changes how you think about every system you touch |
| *The Pragmatic Programmer* — Hunt & Thomas | The philosophy of the craft. Re-read every three years. |
| *Observability Engineering* — Majors et al. | How to actually understand what your systems are doing |
| *A Philosophy of Software Design* — Ousterhout | What good design looks like at the code level |
| *On Writing Well* — Zinsser | Engineering is writing. This is the clearest guide. |
| *Site Reliability Engineering* — Google (free) | How to think about running systems reliably at scale |

---

## The Answer

Remember the two engineers from the beginning?

Same company. Same start date. Same credentials. Three years later, one is speaking at conferences and the other is wondering what went wrong.

You probably assumed it was about skills. About studying harder. About knowing more.

It was not.

The difference was this: one of them treated every month at their job as an *investment*. Every broken thing they debugged, they wrote down what they learned. Every design decision they made, they wrote a brief note on the trade-off and whether it held up six months later. Every system they shipped, they came back and observed how it actually behaved in the wild.

The other one did the same work but *forgot it*. Moved on to the next ticket. Never closed the loop. Never reflected. Never taught anyone what they learned.

Same hours. Same code. Completely different compound interest.

The top 10% is not a secret society of geniuses. It is the group of engineers who treat their career like a system worth instrumenting.

They collect the signal. They reflect on the data. They adjust and improve.

**That is the whole thing.**

---

## One Last Question

**Q: What do I do right now? Tonight?**

Pick the section of this article that made you most uncomfortable. The one where you thought "yeah, I am weak here."

That discomfort is signal. It is pointing directly at your highest leverage.

Open a notebook — physical or digital, does not matter. Write three sentences about what you want to understand better in that area and one concrete action you will take this week.

Then do the action.

Not because you are behind. Not because you have something to prove. But because in twelve months, you will be one of those engineers that people describe as "just different somehow."

Now you know why.

---

*That's a wrap on the series. If you read all seven parts — you are already in the top 10% of people who started this article. Most closed it after Part 2.*

*Follow for more. And if something in here landed differently than expected, the comments are right there. I read every one.*
