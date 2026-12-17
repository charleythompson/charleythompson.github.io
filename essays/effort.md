---
layout: essay
type: essay
title: "The Time Uncounted"
date: 2026-12-12
published: true
labels:
  - Software Engineering
  - Project Management
  - Effort Estimation
---

## Introduction

For my final project in ICS 314, my team developed [Class Detective](https://class-detective.github.io/), a web application designed to assist university students with academic planning. Throughout development, we were tasked with estimating how much time individual tasks would take and tracking our actual effort across two categories: coding effort and non-coding effort. Admittedly, I never gave much thought to my effort estimates after recording them. Whether a task was estimated to take one hour or five, I approached it the same way.

## Estimating Effort

I think one reason I often brushed off the estimates is because of how unpredictable software development can be. It’s true that, as you practice making estimates, you’ll become more and more accurate, but in my head, I always try to prepare for any scenario. An issue that’s estimated to take two hours could end up being much simpler than expected and be completed in 30 minutes. On the other hand, it could end up having some unexpected, obscure challenge that causes it to take five hours. For example, in Milestone 3, I estimated that auditing the project's unit tests would take me 1.5 hours. There ended up being even more gaps in our testing than I realized, and the issue ended up taking me 3 hours, twice as long as I predicted. I understand the importance of estimations in planning ahead, but given that I always try to be prepared for worst-case scenarios, they didn’t change my process in the slightest.

Our project was split into three milestones. Looking back at each milestone, I compared my estimated effort with my actual recorded effort to see how far off my estimates were, and I found an interesting pattern. In Milestone 1, I overestimated the amount of effort issues would take by 18.75%. In Milestone 2, this overestimation leaped to a whopping 79.78%. Then, almost as if I overcorrected my mistakes, I underestimated by 18.82% in Milestone 3.

<img class="img-fluid rounded d-block mx-auto mb-3" width="850" src="../img/effort/effort-graph.png" alt="Bar graph comparing estimated, total actual, coding, and non-coding effort in hours for all three milestones">

Throughout ICS 314, I’ve grown increasingly reliant on AI, and I used AI (ChatGPT, GPT-6.2) to help me make these estimations and track the actual effort. Before I started each issue, I would ask my AI to estimate how many hours it would take. This would look like me sending it an issue along with the course definitions on coding vs. non-coding effort, and then making a prompt along the lines of “How much time would this take me?” Throughout the project, I stepped out of my comfort zone many times, so when the AI gave me an estimate on a task I wasn’t very familiar with, I would often take its estimation at face value. However, on tasks that I was more familiar with, I would sometimes look at its estimation and think, “Hm, I don’t think it’ll take me that long,” and bump the number down a little.

## Tracking Effort

Given that I used AI to help me work on each issue, I also used AI to help me track how much effort each issue took. After receiving a reconstructed estimate based on our conversations and available timestamps, I would often add a little to account for how much time I spent working before and after asking the AI for help. I estimate that each interaction took me about 1 minute to write the prompt, 1 minute to receive a response, and 2 minutes to review and manually adjust the number.

To be honest, I think I’m in a particularly difficult position when it comes to tracking effort. I have predominantly inattentive ADHD, or in other words, “I get distracted incredibly easily.” Because of this, if I were to start a timer when I began working on a task and stop it when I finished, the timer might read four hours, but I may have only spent two hours actually working on it. While AI-assisted reconstruction was certainly helpful, I don’t think it’s necessarily more accurate than using a traditional timer. I think both of these methods have significant limitations, at least for an individual like me.

## What Wasn't Tracked?

For the project, the scope of effort tracking was limited to individual issues on GitHub. While I do think this represents the majority of the work that went into the project, I don’t think it fully encapsulates all of the effort. For example, one of my roles within the team was to plan out and lead a presentation for each milestone. I would spend a lot of time fussing over and planning these out. On the morning of each presentation, I would find myself pacing back and forth across my apartment, rehearsing my points under my breath. I also tend to worry and overanalyze things, so frequently throughout the day, my mind would wander to the project, brainstorming potential problems or new additions that could be made. Another chunk of my time was spent coordinating with teammates and peer-reviewing their work. Much of this work wasn’t associated with a specific issue, and so I feel as though my recorded effort underestimates the amount of time I dedicated to the project.

## Looking Forward

While I wouldn’t say that tracking my effort had much of an impact on my development process, I do think there was some value in being able to look back at the data at the end of the project. It’s true that I face unique challenges when it comes to tracking effort, but I also feel as though I let my awareness of those limitations prevent me from making a greater effort to track my time accurately. If I were to do this again, I would try to track my effort in smaller increments throughout the day, rather than attempting to reconstruct it after completing an issue. I would also like to track effort that isn’t necessarily tied to an individual issue, such as managing the project or preparing for presentations. If nothing else, this experience has made me appreciate the many different kinds of effort that go into developing a piece of software. I understand the value of having these numbers, but I also think it’s important to recognize how much they may fail to represent.
