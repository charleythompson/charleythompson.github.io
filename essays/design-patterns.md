---
layout: essay
type: essay
title: "Design Patterns: A Day at the Office"
date: 2026-12-08
published: true
labels:
  - Software Engineering
  - Software Design
  - Design Patterns
---

## Introduction

<img class="img-fluid rounded d-block mx-auto mb-3" width="400" src="../img/design-patterns/boss.webp" alt="An office manager sitting at his desk with a laptop">

Oftentimes in software development, despite independently working on completely unrelated programs, software developers will encounter the same problems. These problems recur regardless of what is actually being developed and can crop up anywhere. Fortunately, despite the differences between applications, developers can use similar methods to solve these problems. These reusable solutions are known as “design patterns.”

## Singleton

I find it’s easier to grasp concepts when looking at an example. First, let’s say there are five office workers, and each of them needs to print out a document. Now, one way we could solve this problem is to put a printer in each of their cubicles. It makes sense, doesn’t it? They each need to print, so why not give each of them a printer? Well, as you can imagine, this may cause problems. As more workers get hired, that’s more money and space being spent on printers. Not only that, but there’s the logistical issue of maintaining each and every printer. Well, there’s a much more elegant solution of simply placing one printer in a common area to be used by all workers. This illustrates the “Singleton” design pattern. Instead of creating a new instance of a resource every time it’s needed, the Singleton pattern allows different parts of a program to share a single instance.

<img class="img-fluid rounded d-block mx-auto mb-3" width="850" src="../img/design-patterns/class-detective-home.webp" alt="Class Detective home page showing course discovery and academic planning features">

Now that we understand the concept, what does this look like in a real program? One project that I worked on is called “[Class Detective](https://class-detective.github.io/).” It’s an advising tool for students at the University of Hawaiʻi at Mānoa, where they can upload their transcripts and view courses based on what they’re eligible to take. Many features of our application need to read and write information to a database. To do this, we use a Prisma client, which acts as an intermediary between our application’s code and its database. Instead of giving each feature its own instance of a Prisma client, we use a shared function that checks to see if there’s an instance already available. If there is, the function will simply return the existing Prisma client instead of creating a new one. Much like with the printers in our office example, this allows us to avoid unnecessarily consuming resources.

## Publish-Subscribe

Let’s look at another design pattern. Going back to the office, imagine that the boss has an important update to share with the team. Now, he could stand up and waddle from cubicle to cubicle, telling every single employee the news. Technically, this would work, but the walking may be hard on his knees or the talking might give him a sore throat. Isn’t there an easier way to do this? Instead, if every employee subscribes to an office mailing list, the boss only needs to send out a single email for everyone to receive the news. He doesn’t even need to know who’s subscribed to the mailing list. This illustrates another design pattern known as “Publish-Subscribe,” in which information can be distributed to interested parties without the publisher needing to communicate with each of them directly.

<img class="img-fluid rounded d-block mx-auto mb-3" width="850" src="../img/design-patterns/class-detective-login.webp" alt="Class Detective login page with the navigation bar in its guest state">

Publish-Subscribe is another pattern that fits neatly into Class Detective. At the top of the application is a navigation bar, or Navbar. If a user is a guest, this Navbar displays basic tabs that are open to anyone. However, if a user is logged in, the Navbar has links to their private pages. When someone logs in to the application, the Navbar isn’t directly updated by the login page. Instead, a broadcast is sent out by the login page, announcing that the user’s authentication status has changed. The Navbar is able to listen for this broadcast and then update once it’s notified. This way, if there’s another feature that needs to be updated when a user logs in, we don’t have to go back and edit the login page. We just have to make the feature listen for the broadcast.

## Factory

Finally, let’s look at one more design pattern. Let’s go back to our middle manager from the previous analogy. With the money saved from only having to buy one printer, the office is now able to hire new employees. The office needs a graphic designer, an accountant, and a receptionist. Unfortunately, the boss doesn’t know the first thing about the intricacies of these professions and has no idea how to find a suitable candidate. Lucky for him, the HR department specializes in this! Instead of doing everything himself, the boss can simply delegate this task to HR and focus on the tasks he’s meant to perform. This illustrates what’s known as the “Factory” design pattern. Rather than having different parts of a program handle the creation of objects themselves, this responsibility can be delegated to a dedicated function or class.

Class Detective also includes the Factory design pattern. One of Class Detective’s standout features is the ability to add friends and share academic plans with them. This is called our “Friend Plan” feature. During development, it’s critical that the Class Detective team is able to test out our features before introducing changes to the live application. To accommodate this, we have two implementations of our Friend Plan service, one that simulates functionality for development purposes and one that actually communicates with our API. Much like the office boss, our Friend Plan page doesn’t really need to concern itself with which implementation of the service it needs to create. It can delegate this task to a factory function. This way, the page can interact with either implementation in the exact same way, without even needing to know which one it’s using. Similarly, our office boss can hire a graphic designer without having good taste in art himself. If we ever need to change how these services are created, we can make those changes within the factory function rather than the page itself.

## Conclusion

While these three design patterns solve very different problems, they all help us organize resources and responsibilities more effectively. Just as our hypothetical office can benefit from sharing resources, establishing methods of communication, and delegating responsibilities, a piece of software can benefit from these same principles. What’s interesting to me about design patterns is that, despite the seemingly endless variety of software we can develop, many of the problems we encounter share similar solutions.
