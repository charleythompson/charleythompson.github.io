---
layout: project
type: project
image: img/fish.png
title: "Iʻa Quest"
date: Spring 2025
sort_date: "2025-05"
published: true
labels:
  - Java
  - Object-Oriented Programming
  - Git/GitHub
summary: "A two-player Java fishing game based on Hawaiian fish, fishing regulations, and a simulated year of fish growth."
---

Iʻa Quest is a two-player text-based fishing game that I developed with a three-person team for a Java programming course in Spring 2025. The game takes place over a simulated year, with players competing to catch the greatest total length of fish. Players must also follow fishing regulations based on the species they catch. The regulations include legal sizes, fishing seasons, and permitted catch methods. We presented the completed project at the Student Undergraduate Research Fair (SURF) at Kapiʻolani Community College.

<a href="../img/ia-quest-SURF-poster.png"><img class="img-fluid rounded d-block mx-auto mb-3" width="850" src="../img/ia-quest-SURF-poster.png" alt="Iʻa Quest research poster presented at the Student Undergraduate Research Fair"></a>

The game was built in Java using object-oriented programming concepts that we had learned throughout the course. Different Hawaiian fish species were represented through a class hierarchy, while an interface defined information on the various regulations. Fish were stored in an `ArrayList` representing the pond and could grow as the game's months progressed. During each turn, players selected a fishing method, attempted to catch a randomly selected fish, and decided whether to keep or release their catch. Keeping an illegal fish resulted in the player's entire collection of fish being confiscated.

I took on the role of team lead and contributed to several major parts of the game's implementation. I created the initial structure for the main game and worked on integrating the game's core systems. I discuss this approach to structuring software further in my essay [Building Skeletons](../essays/engineering.html). Some of my specific work included the time progression system, the ability for players to return previously caught fish to the pond, and implementing fishing behavior for part of the fish hierarchy.

This project gave me experience working collaboratively on a larger program. I became more comfortable using Git and GitHub to work with separate branches and merge contributions from multiple developers. It also gave me experience coordinating a team while continuing to contribute directly to the design and programming of the finished application.
