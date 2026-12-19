---
title: "Conversation-as-Source"
subject:
layout: post_plain_toc
type: Technology
---

Lately I have been thinking a lot about a quote from [this exceptional xkcd comic](https://xkcd.com/3338/). The quote goes:

"When you get an AI email, how often would you rather just read the prompt they used to generate it?"

In working in software engineering the last 6 months I have found this statement increasingly true. I no longer find that reviewing someone's vibe generated (vibe used lovingly here) code is particularly useful, and I often would rather just read the prompts someone used to generate that code. That is why I recently prototyped and wrote about the [loch](/2026/11/09/git-blame-for-conversations.html) project, which is a step towards the idea of "let's just share our chat sessions with each other".

The insight that generated the quote above is something like: the actual interesting thought was the human input into the model, not what the model generated as a result of it. Following that logic, the actual interesting decisions in a codebase are being made at the prompt level, not at the actual outputted code level.

In this essay I want to look at how we can "share the prompt" rather than the "AI email". This idea started in the industry a while ago as the spec-as-source concept, but has since seemed to entirely die off. I want to propose a new abstraction I am calling conversation-as-source. As in: what if we maintain & share the agent conversations along with their output code?

<!-- toc -->

## Previous thoughts on this direction "Spec-as-source"

To start with let's talk about spec-as-source. [Birgitta Böckeler](https://birgitta.info/) wrote an [excellent post](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) exploring the state of the art as of about a year ago.

I am a visual person, and this chart from that post kind of represents the entire thing for me:

![Levels of "spec-driven": spec-first, spec-anchored and spec-as-source, from Birgitta Böckeler's article on martinfowler.com](/images/conversation-as-source/levels-of-spec-driven.png)

In this post she defines a few different layers of using "spec" as a source code definition. The one I want to focus on here is the spec-as-source, or the idea that the only thing the human actually touches is the spec file, and the generated code is acting more similarly to a compiler's binary output.

As defined by Birgitta: "The spec is the main source file over time, and only the spec is edited by the human, the human never touches the code."

This approach is interesting because it seems to work towards a solution to the problem I stated above. The interesting human work is done at the spec.md level, the generated code is just an output of that. At a first glance this is a step towards the right direction.

However, playing around with it for a few minutes and a few flaws become obvious:

1. **Steerability** - It's actually incredibly difficult to steer an agent from a single prompt. Writing a spec.md and trying to get an output of a (relatively) specific shape is a futile effort. You'll append to the spec something like "please make sure that API endpoints are idempotent" and 9/10 will be built correctly but the last one won't. What do you do then? Edit it to say "ALWAYS make sure..." and pray?
2. **Determinism** - This is sort of a similar problem to steerability, but every time you regenerate the code you get a completely new file, meaning that you are constantly fighting the steerability problem. It's hard to appreciate how important the deterministic nature of a compiler is until you try using a probabilistic one. People have tried making LLMs more deterministic, but no major agent provider today has an API that supports this.
3. **Verification** - Spec-driven really leans on the human to do verification, and really good (ideally deterministic, aka tests) verification loops need to be built and maintained separately.

To me, the biggest problem with this is that we don't drive our agents today via specs. SDD is akin to constantly trying to one-shot a project with an LLM. It's basically "claude please build me a website, make no mistakes" which is a meme for a reason.

That line of thinking is what led me to thinking "maybe the conversations themselves are the source".

## Conversation-as-Source

Conversation as Source is the idea that we maintain a set of agent / llm conversations that generate the output. Rather than throwing away conversations after we merge a change, we treat the conversations as part of the artifacts. Future changes are built by resuming the relevant conversations and bringing up new ideas, rather than by starting entirely new chat sessions. When a colleague wants to tweak a PR, or update/change a feature, they can do it in the same context window as the original changes.

To play with the idea I built a prototype. In my past work I have already built some of the building blocks for this idea. My [ness IDE uses a command line tool called loch](https://getness.dev/announcements/conversation-blame.html) to allow sharing of claude code sessions. Leveraging that as a starting point I created a (very very) rough proof of concept I am calling [`cdd`](https://github.com/frenchie4111/cdd) or (conversation driven development) for short.

## CDD in-action

CDD is built around the idea that agents will be long-term owners of parts of the project. Similar to the structure of ownership that long-term software teams usually develop. As implemented if you want to make a change in a particular area of the codebase, you should ask the agent responsible to make the change (in future-work I will touch on split-ownership, and change review concepts).

Inside of a `TEAM.md` file you define your project at a high level, and the agents that will work inside it. You use `cdd init` and `cdd hire` to generate your initial team members.

For this project we'll just build a simple bookmarks CLI tool.

```none
# Bookmarks

A small command-line bookmark manager. Bookmarks have a URL, a title and
tags, and are saved to a local file between runs. Python 3.12, standard
library only.

## Design

- The domain rules (what makes a valid bookmark, how tags are normalized)
  live in one place, and everything else goes through them.
- Persistence is behind a small API; nothing else knows the storage format.
- The command line is the only user-facing surface. It reports domain errors
  clearly and uses distinct exit codes for "not found" and "invalid input".

## Team

### lead
**Job:** Own this charter, packaging and the end-to-end tests. Break requests
down, hand them to the right owner, run integration, route failures back.

### data
**Job:** Own the bookmark domain model and its persistence. Keep the API
small and stable; other areas depend on it.
**Owns:** domain model and validation; saving and loading bookmarks
**Provides:** *bookmark store*: add, list (optionally by tag) and remove
bookmarks; invalid input raises a domain error.

### cli
**Job:** Own the command-line experience: commands, output formats, exit
codes and error messages.
**Owns:** command-line interface
**Uses:** data's *bookmark store*
```

Building the first version of the project is then as simple as asking the lead agent to start working on the project. `cdd ask lead "please build the mvp"`. It will coordinate work between agents. Conversations are stored persistently in-codebase inside of `.cdd/`. At any time you can ask a specific agent for something `cdd ask cli "can we add examples to the help script"` or resume their entire conversation in interactive mode (claude tui) `cdd open cli`.

## Rough conclusions from this project

It works honestly _better than expected_ but still _nowhere good enough to be something I base a project on_.

### What seems to work well:

Changes get routed to agents that already understand what they are working on. A change can be implemented faster because it doesn't need to blindly search.

Also, I really love being able to resume conversations on a project functional level. For my particular brain, resuming a conversation is a much faster way to "page in" to a part of a system than otherwise starting from scratch.

### What doesn't seem to work well

What doesn't work I think breaks down into two categories.

The simplest one is just tool refinement. There are a lot of rough-edges and weird quirks. The CLI is clunky to use. Right now you have to manually specify the sub-agents, and understand a lot about how CDD actually works. Ideally this would be a system that just magically plug-and-plays into your agent harness. Similarly, there are no caveats for "merging conversations", so two human developers can clobber each other or cause merge conflicts in the .cdd/ transcripts, again likely solvable with some better tool level engineering.

There are deeper problems with this kind of approach though, and that is where the more interesting future-conversations will probably live.

One is that we are now increasingly dependent on context-windows. If agents live literally forever (or at least forever from the perspective of the codebase), we will obviously have a problem of infinitely increasing context windows. I think that this is less of a problem than it may seem though. If we think about the agent as a similar unit to a "developer who owns this codebase". The recent context window represents "what we did recently in this area", and the compaction summaries represent "what I remember about how/why this stuff works". In a way we are getting closer to simulating the software developer.

The other more systemic one is that "a file is owned by a single agent" is inherently quite limiting and unrealistic. Some amount of ownership seems important in a concept like this, but limiting things to specific files ends up feeling rigid really fast. Who owns the type definition files between an interface? What happens if an agent who is investigating one issue wants to clean up a few files related to what they are working on? I think a future evolution of this concept would allow for any agent to edit any file, and then instead use the "owner" agents as code reviewers.

## Final thoughts

Ultimately I think that CDD is a really cool idea, but still not exactly the right level of abstraction. It's a bit tricky to use and introduces new problems which don't have obvious solutions.

However, I think it does add to the argument I have been making for a while [1](https://www.staycaffeinated.com/2026/11/05/the-future-is-multiplayer) [2](https://www.staycaffeinated.com/2026/11/09/git-blame-for-conversations). That we should **absolutely be checking in our conversations alongside our code**. More and more often the actually interesting information is coming from the conversation input than the code the LLM outputs as a result of it.

Anyways dear reader. As always I see this kind of essay as an ongoing conversation and I would love to hear from you about if any of these even makes any sense. Feel free to find me at [mdl0394@gmail.com](mailto:mdl0394@gmail.com) or sign up so I can send you an email when I write more.

{% include stay_connected.html %}

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
