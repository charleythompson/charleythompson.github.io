---
layout: essay
type: essay
title: "Quarantined Code"
date: 2026-12-16
published: true
labels:
  - Software Engineering
  - Project Management
  - Configuration Management
---

## Introduction

Before taking ICS 314 in fall 2026, I had little experience collaborating with a team or working on a large software project. Most of my previous programming experience involved isolated assignments, with only two exceptions. In ICS 314, the hands-on experience of working with several teammates on a large final project was invaluable to my development as a software engineer. I learned that developing software with a team presents an entirely different set of challenges than developing software on your own, namely organizing work, coordinating with others, and managing changes to a shared codebase.

## Issue Driven Project Management

My team’s final project, an academic planning tool called [Class Detective](https://class-detective.github.io/), was a large undertaking with many moving pieces. While everyone on the team may understand broader tasks like, “Our application should let you add friends”, it can quickly become overwhelming when trying to answer, “Okay, now how do we do that?” Well, the answer involves a long list of smaller tasks, many of which turn out to be more complicated than we initially anticipate. The task “Let users add friends” becomes “Add a friend page”, “Store friendships in the database”, “Add friend requests”, and so on and so forth. Then those individual tasks may be split even further into smaller tasks. What initially seemed like a single feature can quickly become an overwhelming number of tasks to keep track of.

The term ‘Agile Project Management’ is the broad philosophy of developing software in increments so that developers can regularly adapt to unexpected challenges. Under the umbrella of Agile Project Management is an approach called ‘[Issue Driven Project Management](https://courses.ics.hawaii.edu/ics314f26/modules/project-management/)’, or IDPM. This method involves organizing a project's development into milestones, then dividing those milestones into smaller, individually assigned tasks called issues.

Our project, Class Detective, utilized IDPM to organize development into three milestones. Within each milestone, we used GitHub to create issues, assign them to individual team members, and keep track of the project’s general progress. Each milestone began with each team member being assigned at least two issues, with many issues going unassigned. As team members wrapped up an issue, they could assign themselves to a new one and continue working. This approach helped every member of the team understand exactly what they were responsible for, and allowed us to easily visualize how far we had come and how far we still needed to go. As unexpected problems arose, we frequently added new issues to the board.

<img class="img-fluid rounded d-block mx-auto mb-3" width="850" src="../img/software-dev/m1.png" alt="Class Detective’s Milestone 1 project board on GitHub">

I think the ability to split a large task into smaller tasks is an incredibly important and underrated skill to have. Outside of software engineering, I’ll sometimes feel overwhelmed by complicated tasks, and the most helpful thing for me is to break those tasks down into a series of very small tasks. Moving forward, I’d like to be more mindful about applying this same methodology to my personal software projects. If I were developing a video game, for example, rather than approaching the game as one enormous undertaking, I could organize its development into milestones and create individual issues for its various systems. Even without a team, I think having this structure would make developing software significantly more approachable.

## Configuration Management

Once we’ve used IDPM to establish which team member is responsible for each task in Class Detective, another problem arises. How do the four of us make changes to one program, without stumbling over each other and interfering with one another’s work?

This is where a practice called ‘[Configuration Management](https://courses.ics.hawaii.edu/ics314f26/modules/configuration-management/)’ becomes incredibly important. Configuration Management is a broad term to describe the practice of tracking and managing changes to software throughout its development. In Class Detective, this manifested in the form of version control via Git. Each issue would be assigned its own individual branch (a separate development space) that belonged to one member of the team. This gave each team member their own space to work on an issue and not have to worry about other team members making unexpected changes.

Once a team member completed their assigned issue within its individual branch, they would submit a pull request on GitHub, requesting that their changes be merged into the main version of the application. Our team had a policy where an individual team member could not merge their own pull request. Another team member had to review their code and merge it for them. This peer review policy made it so that almost all changes to the live application were reviewed for stability and functionality. This, combined with the issues having their own branches, created a sort of ‘quarantine’ system where team members could freely experiment with solutions and be confident that their work wouldn't directly affect the live application before being merged. If, on rare occasions, a pull request that introduced a problem were to be merged, the version history allowed us to very quickly pinpoint exactly what caused a problem and how to either revert or fix it.

As with IDPM, I think Configuration Management may appear on the surface to be most relevant for team projects, but the strengths carry over into individual projects too. Before ICS 314, I rarely made use of version control in my personal projects. After working on Class Detective, I now see the value in it across all types of software development. Having separate branches allows me to freely experiment with new features without compromising an existing, functional version of the program. In game development, for example, I could use a separate branch to experiment with an entirely new gameplay mechanic.

## Conclusion

Sometimes, when learning something in the context of a course, I find myself thinking “It’s neat, but seems mostly like a hassle, and I can’t really see myself actually doing this in the real world.” When it comes to these aspects of software development, I absolutely believe these are incredibly valuable techniques that I will continue to practice. I’ve always understood the importance of incremental development and version control, but had little experience putting these concepts into practice until my final project. Looking back at my experience with Class Detective, I’ve come to appreciate how much of software engineering extends beyond writing code. Having a structured approach to organizing tasks and a way to quarantine experimental changes has made developing larger pieces of software feel leagues more approachable. Regardless of what kind of software I find myself developing in the future, I expect these two practices to continue to influence how I approach my work.
