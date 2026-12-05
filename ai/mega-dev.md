# Mega Dev

## Mechanics Behind Generate AI

- During training, the labs are using "markers" (so far I've only read about HTML-like tags, for example `<|im_start|>`) which are used to denote where a given message start, ends and _who_ wrote it.

  - Think of those as punctuation. Without those special "tags", the model would have a really hard time knowing where a given sentence starts and ends. In addition, it would have really hard time to distinguish between the _system prompt_ and the _user input_.

- Tools, which you know very well, allow us to _extend_ the model capability that go beyond it's original training data set.

- The _agent_ is "just" calling the LLM in a loop and appending results of the tool calls into the history.

## Kickoff

- When introducing agents to a codebase, **consider running a "can you efficiently work in this repo" sweep**. You would be surprised how many things the agent can find. **This is an excellent way of finding all the inefficiencies in the repository**, especially as it relates to agents.

- Agents can help you improve your harness. Agents can improve your agents. Agents can improve themselves.

  - **The core principle to remember is that YOU CAN AUTOMATE A LOT OF IMPROVEMENTS**. Let agents run themselves. Let them find issues and fix those!

- Agents flourish in tedious. Previously, we steered away from tedious because we had better things to do, but those tedious things are also valuable.

  - Now you have a superpower: you can offload the tedious to agents and focus on the most important parts.

## Steering Models Through Context

- Context is _very_ important.

  - Every compaction is lossy. Keep that in mind for long-lived agents.

- Your `CLAUDE.md` or `AGENTS.md` should, most likely **not contain any code paths**.

  - The models are quite capable and can _discover_ the code-paths themselves.

  - **What you want to put there: things that are not obvious**, things that you see agents often miss.

- The `description` field in the front-matter for skill files is **to tell the model what the skill does and WHEN the skill should be used**. All of this should be written in a short format. It's imperative that the descriptions are short as those are get pulled into the model context.

## Building Knowledge Systems

- **Your "knowledge system" should just be your codebase**.

- The best thing you can do is to make your codebase simpler and easier to understand for _you_ and _your agent_.

  - If you have consistent patterns in your codebase, your agent will follow them.

  - If you have a good file structure established, your agent will follow that structure.

  The point here is that agents have a harder time noticing that a pattern is _not_ optimal (or that code is repeated) than you do.

- **Make it explicit that agents can "ask dumb questions"**. While reading the "thinking blocks" of LLMs, I've noticed that they can _imply_ a lot of things. Things that they should really ask about. Make it easy for them to _ask_!

## Working with AI Harnesses

- The harness is not the UI or the MCPs; it's the agentic loop and its capabilities.

  - You _should_ extend it with the things that are important to your workflows, like various MCPs and skills.

- Harness lock-in is a thing, especially when we talk about big AI labs. Try moving from Claude Code to Codex when you have a robust setup in each. Good luck!

- The harness you use should allow some degree of customization.

  - Customizing things very extensively is a double-edged sword. Your harness might be great, but what if you need to switch? I personally do not buy this argument, but I can see it being valid for some.

## Building Workflows, Not Tool Stacks

In this lesson, Theo talked about the markdown files being pretty much "the code" at this point.

By "workflows," they mean skills that you can compose with each other.

Some good points:

1. Audit and see how agents are using the skills you already have. Perhaps there is something to fix?

2. Doing something with the agent (talking back-and-forth) and then writing a skill file as the artifact from that back-and-forth is a good way to create a high-quality skill.

---

So far, we talked about the basics. That's good, as those are always needed, and it's nice to remind ourselves about how things work on the most basic level. Theo's content focused on the _why_ and not the _how_. Interesting, and I would say a valid choice, given that nowadays the _how_ could be offloaded.

The most important things we talked about:

1. The "agentic loop" is nothing but a glorified model invocation call in a loop.

2. Tools give the model lots of useful capabilities that greatly increase its usefulness. Remember that MCP servers also expose tools.

3. The _harness_ is the layer around the model **and something that gets pretty much all the attention nowadays**.

4. **The better your codebase, the better the agent output**. Engineering principles still apply.

---

## Agentic Primitives

- You have the _agent loop_, the _instructions_ you give to the agent, the _context and the memory_ the agent has, and the _tools_ available to the agent.

- **Do not treat the agent as a black box**. Instrumentation is critical. Without traces, it will be very hard for you to understand what happened and why it happened.

- In recent months, a new concept has emerged: the so-called _context engineering_.

  - It's nothing more than a proper acknowledgement that **what data you push into your agent's context, and how much of it, is very important and greatly influences how the agent works**. This is not only about the system prompt. Keep in mind that all the tool calls, and their output, also land in the context.

  The more stuff in the context, the bigger the payload, and thus the more expensive and slower the response is (that is why we have [message threads](https://platform.claude.com/docs/en/build-with-claude/message-threads) in some APIs).

- Context is not infinite. The size of the context has gotten bigger, but that does not mean you can cram literally everything in there. That is why you might want to give the agent a "memory" functionality. Doing so opens a whole can of worms related to extracting only the relevant data from the memory, and so on, so be careful here!

## Building an Agent

- Anything you _can_ do in code, you _should_.

  - For example, the agent should not decide whether the user _can_ or _can't_ access some data, all of this should be handled in code!

Overall, I'm unsure if this section of the workshop is valuable at all. It's a big code walkthrough, which does not provide enough substance to be useful.

## Q&A

- Side note: Angie mentioned something interesting that I usually forget: _building_ and _testing_ the code are two different mindsets.

  - If you build, and then immediately attempt to test the code, you might be influenced by what you _know_ about the code. This might mean missing some "obvious" cases that might or might not work! It is always good to take a deep breath before testing anything that you worked on and attempt to "switch the mindset" a bit.

- Related to testing, but also to the product-engineering as a whole: _your next customer might be an agent_.

  - To me, that's quite depressing, but it is the reality. I struggle with this myself where I'm unsure if investing a lot into visual aspect of what I'm building makes sense given agents do not really pay attention to the UX.

- Not everything needs to be _agentic_. That is something I learned as well. **Deterministic code is still much cheaper and much more reliable than any agent can be**.

## Multi-Agent Collaboration

- It turns out, there is **[a specification](https://github.com/Agent-Card/ai-catalog) for discovering external agents called "AI Catalog"**. The spec is driven by _Linux Foundation_ so it seems legit.

  - The communication between two agents is done via [A2A protocol developed by Google](https://a2a-protocol.org/latest/specification/).

- Using durable-execution layer for running the agents might make creating evaluations easier.

  - I believe you could then "reply" the message at any given state of the agent workflow quite easily.

--

## Mechanics Behind Product Engineering

- Kent started with a few examples of _product decisions_

  - Gmail: give everyone all the space. The storage size used to be very small back in the day. They made it so you do not have to worry about removing your old emails (adding a great search functionality on top also helped).

  - Instagram: after talking to users, they focused only on the "sharing a photo" aspect of their app. This worked great for them.

  - WhatsApp: instead of adding games, and other features the competitors added, they focused on messages and only on that.

  **We now can have agents write most of our code, letting us focus on making _product_ decisions**.

- If you tend to get lost in technical details, now it's the time to take a step back. **It's no longer about the output (it never fully was). Now it's all about _outcome_**.

  - It does not matter how many tickets you close. It does not matter how many lines of code you (your agent) output. All that matters is the _result_ – the tangible _outcome_ of your work!

- No matter how good the agents are, **you own and are accountable for the thing that agents build**.

- To some extend, your job now is to "move up the abstraction layer". You should be on the hunt for making your agents do more of your work, so you can focus on what's important and essential.

- Agents can go beyond code, we just need to stop and consider their capabilities. One neat trick is to ask the agent about "what am I missing" or "what are the unknown unknowns?" or "what you do not know?".

  - It might sound a bit silly, but consider how many times you reflect on what you do not know. Probably not that often, right? But those questions are _really_ valuable. They help us discover potential traps and one-way-doors that, in the future, will make it really hard to change the system.

- **To some extend, your job is to now decide what DOES NOT matter and focus only on things that do**.

  - Previously, you might have gotten help on this from the product manager. Now it's on you. That's fine, and exciting! You have more ownership and leverage now.

## Translating Intent into Agent Work

- Every time you have an architecture discussion with the agent, **consider the output of this discussion to be an ADR**.

  - You most likely made a lot of decisions during this session. Those decisions carry weigh and are important context. By writing them down, you give the future you (and the agent) more information about the _why_ something was done.

- Kent also showed us the "primitives file" – a `.yaml` file where each primitive they have in the codebase is listed. **The idea is to nudge the agent into re-using what the codebase already have instead of creating a new thing**.

  - That file contains entries for the "files" the primitive is defined in and the documentation for that primitive.

  - The idea is for the agent to read this file and then know what files it needs to load when using a given primitive.

- Giving the agents a way to test their changes is critical. **Tests are often not enough**. Testing changes end-to-end is the most valuable thing you can enable for agents.

## AI-Native Product Development

Kent touches on something quite interesting here: **previews, architecture diagrams, etc could be useful for you, but they also _force_ the agent to actually consider the approach they take**. When writing such diagram, the agent can be like "hey, so this is not right, let me reconsider...".

Relevant to what I'm working on, Kent has _three_ AI reviewers running on each PR and they each find different things. That's quite fascinating to me. I wonder if a good strategy is to literally run the same agents multiple times on a given PR?

Determinism is the way to go since you do not have to pay anything (apart from the compute) when running linting checks. **Shift as much as possible to the linting checks**. Those are very reliable and you can catch surprising amount of issues this way, way before any kind of AI reviewer runs on the code.

## Verifying Product Outcomes

- Feature flags! They allow you to turn one-way-door decision into two-way-door decision.

  - Those are great, but they can accumulate and cause debt if you forget to remove them.

- Kent talks about the "ship report" - basically the agent is monitoring the PR pipeline and makes sure that all is well after it's merged.

- Backups are still a thing. No excuses, especially when you let agents merge changes in your repo.

## Products That Learn After Release

- **Giving agents a way to "complain" and report friction** is a great way to learn what's broken in your setup.

  - The issue with agents nowadays is that they are _very_ happy to find workarounds. Ton of workarounds for every problem you might have. So your stuff might be broken, but the agent might still conclude that everything is fine!

- When writing code manually, you naturally go through the cycles of _expanding_ and _contracting_ the codebase – you clean up after yourself. With agents, that is usually not the case. Their default mode of operation is "more stuff".

  - That is quite problematic. With time, your codebase will grow and tests will take a very long time to execute. **Consider a daily/weekly/<whatever time frame> job that would look at things you could delete in your codebase**.

- Cleanup does not only pertain to code. **It also applies to the documentation**.

  - Kent mentions that agents often write documentation as if they were writing a changelog. **We can amend the docs via agent CRON job or similar methods**. Anyway, the name of the game is cleanup!

## Q&A with Kent

- ADRs are very important. Make sure to instruct your agent to write them. But how would you keep them up to date? You have a CRON job that runs, looks at the past PRs and updates the documentation / ADRs.

- Kent mentions that they would not bother with a custom code-review solution. They bet on the fact that agents will be so good in the future that no code review will be needed. I'm 50/50 here.

  - Betting on agents improving makes sense to me, but then how would you ever expect a 3rd party offering to integrate with _your_ codebase perfectly? I'm unsure that's possible.
