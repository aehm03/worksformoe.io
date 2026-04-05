---
title: Never send a parrot to do a turing machines’ job
date: 2026-04-05
---

Gregor Hohpe coined the term “Never send a human to do a machines job” in his 2020 book [“The Software Architect Elevator”](https://architectelevator.com/). The gist of his argument is that you should automate as many of your business’ repetitive and uncreative tasks as you can, especially around IT infrastructure and software delivery. For example letting humans set up servers is prone to errors, boring and slow. The same goes for testing, building and distributing your software. He goes even so far to argue against the typical counter example of infrequent tasks: if you do those manually you will certainly make mistakes because you are not used to them. Having them in code beats every ambiguous and misunderstandable how-to guide. 

Today most developers are used to infrastructure as code and CI pipelines. However AI creates a new opportunity for task-executor missmatch: using a language model (which produces non-deterministic output by definition, and hence can also be characterised as a stochastic parrot) to achieve something that a regular computer program can do faster, more reliable and with less need for human correction or oversight. 

Examples for this are:

- Telling a coding agent in markdown how to indent your code and to use camel case for variables. Just use formatting and linting. This may sound trivial but it is not in terms of burning tokens and overloading the context of your coding AI with low-density information
- Instead of telling “NEVER COMMIT ON MAIN” you should create a branch-protection rule
- When your AI agent fails to select the correct MCP tool to fetch some data. Take it as a hint that you do already know wich data you need at this point in your workflow and just call the corresponding API directly.

From these examples we can derive that an output which can be specified and verified deterministically (like a well formatted code base) or a control flow that is known or can be derived from rules should not be delegated to an LLM.

I can only guess why these anti-patterns are too prevalent but my hunch is people are doing this because:

- They entered programming together with AI and have no clear mental model on the difference between both
- Editing markdown is initially easier than setting up a proper CI system, so its a form of very drastically and shortsighted local optimization.
- Having used AI for a task is a benefit on its own for people who just very exited about the topic and in places that create wrong incentives

Whats the problem? This introduces additional complexity, latency (AI is something that runs on someone else’s server) and cost at unnecessary places instead of using AI for actual interesting tasks that are in need for semantic understanding (in analogy to freeing up humans for the creative work). You will waste a lot of time trying to solve self-created problems and need to observe and patch holes in a system that is non-deterministic and therefore does not allow to reproduce errors.

So: never use AI for deterministic systems when the task is fully specifiable and stable. Feel free to use AI to create that deterministic program if it helps you though.

There is one exception to this rule: you can use AI to spike out and speed up an initial solution. For example if you know that you want to use a classification algorithm to detect the sentiment of your users comments but don’t have data or time to train on yet, you could use an LLM to close this gap in your system quick, iterate on the feedback that you get from it, and replace it with a simple classifier when you have gathered the training data from user interaction. Be aware though that temporary and quick solutions tend to stay longer around than planned.
