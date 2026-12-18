---
layout: project
type: project
image: img/class-detective/logo-black.png
title: "Class Detective"
date: Fall 2026
sort_date: "2026-12"
published: true
labels:
  - TypeScript
  - Next.js
  - React
  - Prisma
  - PostgreSQL
  - Playwright
summary: "A collaborative academic planning web application for UH students to explore course eligibility, build semester plans, and compare schedules with friends."
---

[Project homepage](https://class-detective.github.io/) · [Live application](https://class-detective.vercel.app/) · [Source code](https://github.com/class-detective/class-detective)

## The Problem

Planning with friends can sometimes be a back-and-forth process. Let’s say you and your friend are two students who are planning your next semester and want to take a class together. The conversation may go something along the lines of:

> “How about this class?”  
> “That sounds fun, but I already have another class at that time.”  
> “Oh, how about this one?”  
> “I’m free at that time… but it looks like I’m missing prerequisites and can’t take it.”

What should be a fun and collaborative process can very quickly become a tedious ping-pong of comparing schedules, checking prerequisites, and sifting through course catalogs. For our final project in ICS 314, my team was tasked with addressing a unique challenge within the UH community, and this was the frustration we set out to solve. We developed Class Detective, an academic planning application for University of Hawaiʻi students that places an emphasis on coordinating with friends.

## How it Helps

So, how does Class Detective make collaborating easier? Students can begin by uploading their transcript to our application. With this information, Class Detective is able to identify which classes they may be eligible to take based on their completed coursework. From there, students can build an academic plan across multiple future semesters. Finally, they can add friends and choose which plans to share with them. Using our shared planner system, students can easily see how their schedules compare with those of their friends, and it even marks areas of shared downtime so that students can easily find time to meet up for studying or food breaks.

<figure class="text-center my-4">
  <a href="{{ '/img/class-detective/dashboard.png' | relative_url }}"><img class="img-fluid rounded" width="850" src="{{ '/img/class-detective/dashboard.png' | relative_url }}" alt="Class Detective dashboard displaying a student profile, friends, and academic history"></a>
  <figcaption class="small text-muted mt-2">The Class Detective student dashboard.</figcaption>
</figure>

## My Contributions

My technical contributions to Class Detective extended across several of the application's core features. One large undertaking was the development of our academic planner, which allowed students to organize courses across multiple semesters and visualize their weekly schedules. I also worked on the dashboard and collaborative planning features, helping bring together students' academic histories, semester plans, and friendships into a cohesive experience. The work I’m most proud of is the effort I put into designing the shared schedule system. One of my main concerns was making the schedules of two different students easy to interpret within a single interface. I wanted students to be able to identify shared classes, scheduling conflicts, and periods of shared downtime at a glance.

<figure class="text-center my-4">
  <a href="{{ '/img/class-detective/friend-page.png' | relative_url }}"><img class="img-fluid rounded" width="850" src="{{ '/img/class-detective/friend-page.png' | relative_url }}" alt="Shared weekly schedule comparing two students' classes, overlapping sections, and shared downtime"></a>
  <figcaption class="small text-muted mt-2">The shared schedule interface, highlighting each student's courses, shared sections, and shared downtime.</figcaption>
</figure>

As the project transitioned into refining the existing systems rather than adding new features, much of my work shifted toward improving the reliability and integration of the program. This included improving how the application interpreted course prerequisites, developing automated tests for course eligibility, and expanding our department discovery, which increased the number of discoverable UH Mānoa departments from 98 to 151 in our testing. One particularly scary evening, the UH course data API had a partial outage, which caused almost our entire application to become nonfunctional. In response, I worked on implementing two safeguards: allowing available course data to be retrieved even when other requests failed, and storing previously retrieved course data so that users could continue accessing it during an outage.

Outside of my technical contributions, I also did a lot of work coordinating the development of the project. Our project was split into milestones, using [Issue Driven Project Management]({{ '/essays/software-engineering.html' | relative_url }}) to coordinate our work. At the end of each milestone, our team presented our progress to our classmates and professor. I took on the role of coordinating and leading each presentation. I would take a look at our progress and try to organize a flow so that I could hit every important bullet point in each presentation. Before each presentation I would also consult with my teammates and ask them which aspect of the project they felt most comfortable presenting, and occasionally I would give them speaking notes such as, “Make sure to emphasize XYZ because it’s relevant for the next segment.” In our presentations, I tried to emphasize not only our individual accomplishments but also how those accomplishments fit into the broader development of Class Detective. Outside of coordinating presentations, I also helped maintain our project documentation, organize our milestone boards, and review pull requests. These responsibilities encouraged me to keep tabs on the progress of the application as a whole, rather than getting tunnel vision on my own tasks.

## What I Learned

The most valuable thing I gained from Class Detective was a better understanding of software development beyond the scope of individual programming tasks. In my previous projects, I rarely had to consider how my work might affect another developer or how a seemingly small design decision might impact an entirely separate feature. As development continued, I became more accustomed to asking these kinds of questions and considering the broader implications of my decisions. I also gained an appreciation for the amount of planning, communication, and coordination that goes into developing a large application. I’m proud of what our team was able to accomplish and I appreciate how this experience has changed the way I approach software development. I hope to carry many of these lessons into my future projects.
