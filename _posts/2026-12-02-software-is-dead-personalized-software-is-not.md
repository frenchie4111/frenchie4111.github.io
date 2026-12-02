---
title: "software is dead, personalized software is not"
subject:
layout: post_plain
type: Technology
---

"software is dead, software is dead, software is dead" they keep saying (or at least, I keep saying that). This is a fun/quick thing to say in a world where you can spin up an app for yourself in minutes. But obviously it's not true. Software as we know it is certainly dead, but it seems to me like we are heading toward a world where there is dramatically more software, not less.

The maybe more specific and correct way to put it is: "selling boxed software as a business is dead". In a world where my $20 codex subscription can re-build any app on the app store, why would I ever pay anything for apps on the app store?

Over the last year, I, like many of my more-senior software engineer colleagues, have had the time of my life replacing everything in my life with software I built. I have built so many things that I haven't had time to write about them.

To list a few:

- [ness](https://getness.dev) an agentic IDE that I use to build everything else
  - and its associated tool [loch](https://github.com/ness-dev/loch) used to track agent history
- [grow](https://www.growalittleeveryday.com) a flashcard app I built literally because I didn't like anki, and I am learning to speak German
- a bunch of random tiny apps:
  - [meeting-alert](https://github.com/frenchie4111/meeting-alert) a tiny app to make sure I make it to meetings on time
  - [midterms-watcher](https://github.com/frenchie4111/midterms-watcher) a tiny app to watch the midterms so I wouldn't doom-refresh all day
  - a few small game prototypes
  - an app that has good countdown widgets for my girlfriend because she was excited about our cabo trip
  - an app to help my girlfriend and I track our sunday cafe visits
- a few world of warcraft addons, because I am playing with my girlfriend
  - coinwise - an in-game auction house trading analytics/automation system I built so we could pay for our level 40 mounts
  - zonequest - a replacement for the quest tracking UI because she was frustrated with how it didn't have good filtering
- probably a bunch of things that I am forgetting, these project timelines spanned from 5 minutes to 8 months so definitely some got missed in the middle

I say all of this not to brag, but just to show how much personalized software can be written right now. And to serve as evidence for the points I want to make next. Overall my thesis statement is:

**software is dead, personalized software is not**

I believe that in the future we will all have software that is personalized specifically to the things we want out of our computers (phones included). Rather than searching an app store for a half-correct version of the app we imagined, having it be riddled with advertisements, and sort of cobbling together a solution to our problem, we will just open a chat box, type in what we want, and a new app will be on our phone to solve our specific issue.

That's the idea that spawned a project that I call [**Blank Slate**](https://github.com/frenchie4111/blank-slate). The idea was "what if I could download an app that is literally empty, tell it what I want it to be, and it will become the app I wanted". So rather than something like lovable where they are more focused on building apps for someone else (or something like [major](https://www.major.build) which is the same but for enterprise), I wanted something for **me**. The guy who has sat through literally 10 app store approvals this year just because he wanted to get an app onto his girlfriend's phone.

<video src="/images/software-is-dead/blank-slate-demo.mp4" autoplay loop muted playsinline controls style="width: 320px; max-width: 100%; display: block; margin: 2.5em auto 2em;"></video>

This app is intended mostly to be a personal prototype, to help me explore the ideas in this space and understand what might actually be possible today.

The core loop is basically:

- Press "New App"
- Tell the agent what you want
- The agent builds an app for you
- If you want it to change, press the blank slate icon and tell the agent what you want to be different

Technically:

- It all runs on your own OpenRouter key
- The agent harness is all running locally on your phone (closing the app kills the agent)
- The custom app is built as a react-native (expo) app that runs inside the same runtime as blank-slate itself (with a bit of definitely-not-secure-yet sandboxing)
  - Basically any native module you would want comes pre-installed so the app can access camera, haptics, etc etc

The app has allowed me personally to build a whole bunch of silly ideas in a really small amount of time. I wanted a pomodoro timer, so I have one. I wanted a midterms mobile app, so I have one. I wanted to track my girlfriend's immigration status somewhere, so I have an app for that. I wanted a mobile idle game with no in-app purchases, so I have one. The list goes on and on. Once you have the canvas (or blank slate, lol) your imagination really starts to run wild.

The app is quite cool. There are a few technical limitations that mean I will probably not release it for real (notably: [it will never pass app store approval](https://developer.apple.com/app-store/review/guidelines/#mini-apps)). But if you have your own apple developer account it's very easy to tell claude to install it on your phone for you.

## Most users are not product engineers

After using the app for a while, and having my girlfriend try to make a few apps, I think something like this is useful, but the most notable thing I learned watching other people use it is: "Most users are not product engineers".

This has maybe just been an exercise of [me re-affirming my own bias](https://www.staycaffeinated.com/2026/02/06/ai-doesnt-change-the-job) but watching non-engineers try to reason about building an app has re-affirmed to me that the job of a software engineer has never been about writing the code. The job of a software engineer is to listen to users, hear about their pain, and figure out what shape the solution should be in. Normal everyday users (my girlfriend) are very familiar with their own pain, but not super familiar with the process of actually building stuff to solve their own problem.

I am not saying that generative AI will not be able to solve this part of the problem too. But from my observation, they don't seem to be solving the problem yet. As the late Steve Jobs might have said once: "building products is more about saying No to customers than it is about saying Yes". The AI we have built so far is naturally a lot more of a sycophant than your average product engineer, and that will probably be the next hurdle we need to jump to build AI product engineers.

## Some effort to combat this

Along the way, while playing with this problem I built two things I thought might help. The first one was kind of just for fun, I built a vibe-app store:

![The vibe app store, showing AI-generated listings for a "focus timer" search](/images/software-is-dead/vibe-app-store.png){: style="width: 320px; max-width: 100%; display: block; margin: 0 auto;"}

I thought it would be fun to have an app store where none of the apps exist yet. You search for something, AI generates product listings and screenshots, and when you install it on blank slate it literally builds the app for you.

The second one is maybe more obvious, but brought me back to a problem I have been struggling with in other parts of my work lately: the ability to share apps. What does it mean when I can share an app I built with you, and then you can turn around and modify it into something new? How do I, the product engineer, continue to support that software, even after you have customized it yourself?

## How do product engineers deliver software that is customizable?

The answer is I have no idea. I have been working on this idea as part of [ness](https://getness.dev). For that kind of tool (a developer tool specifically based around being able to adapt a bunch of AI agents into somebody's work process), it's really important to allow as much flexibility as possible.

Traditionally vscode/atom/vim/emacs have all been very customizable through plugins and flexibility. But this has always been limiting in some way or another. What does it mean for software like ness when a developer wants to change the core of the machine, not just the display layer? In ness a user re-built a bunch of the system in order to allow for automation of agents based on incoming tickets. That certainly could have been supported with a sufficiently clever interface, and a lot of hard work battle testing the ness-side, but would that amount of work ever allow for the flexibility that all ness users desire? Or put another way, would it allow for all of the flexibility that generative code agents allow for?

Personally I have been managing this by keeping my own local fork of the project, rebasing and re-applying all of my own custom changes on top of a new release. This has been _fine_ so far, and seems like it might be roughly the way things are headed. The biggest issue I have with this system is that it's not automatic, and it takes a really long time to apply the patches (at this point I have 8 patches and it takes on the order of 30 minutes for codex to work through the conflicts).

The other major problem I have is that the only users who can customize ness are people willing to have their own local fork, install the build tool chain, and sign their own apps (or are willing to deal with unsigned apps and can put up with all the jankiness). It is another even harder thing to ship a way for any user to customize using a similar system. If anyone has any good ideas on how to build this, I am all ears.

Thanks again for reading my rants dear listeners, as always I offer no good answers and only a load of new questions. If you get a chance to check out blank slate, or anything else I have been working on, I would love it if you reached out to me: [mdl0394@gmail.com](mailto:mdl0394@gmail.com)

<div style="height: 50vh;" aria-hidden="true"></div>
