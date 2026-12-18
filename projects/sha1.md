---
layout: project
type: project
image: img/sha1.png
title: "SHA-1 Implementation"
date: Spring 2026
sort_date: "2026-05"
published: true
labels:
  - C
  - Algorithms
  - Bitwise Operations
summary: "An implementation of the SHA-1 hashing algorithm in C based on the FIPS 180-1 specification."
---

For this project, I implemented the SHA-1 hashing algorithm in C. Basically, the goal was to take an input message and turn it into a 160-bit message digest. Many of my assignments prior to this involved a lot of user interaction and freedom to take creative liberties, but for this assignment I had to use the [FIPS 180-1](https://csrc.nist.gov/pubs/fips/180-1/final) specification as a strict guide. Although SHA-1 is [no longer recommended for modern security applications](https://www.nist.gov/news-events/news/2022/12/nist-retires-sha-1-cryptographic-algorithm), implementing it was a valuable exercise in understanding cryptographic algorithms and working from a technical specification.

Before SHA-1 could actually calculate the hash, the input had to be prepared. First, my program reads the user input and adds the required padding. Then, it figures out how many 512-bit blocks are needed and converts those bytes into 32-bit words. Next, each of the 512-bit blocks is expanded into a sequence of 80 words that are used during the hashing process.

Once the input was prepared, the program had to repeatedly mix the data using bitwise operations and circular shifts. For each 512-bit block, SHA-1 performs 80 rounds of operations, updating five 32-bit working values that ultimately contribute to the final hash. Following the specification, I split some of these steps into smaller functions, like `circleLeft()`, `f()`, and `K()`, which made the algorithm easier for me to understand and debug.

<img class="img-fluid rounded d-block mx-auto mb-3" width="344" src="../img/sha1.png" alt="Diagram of the SHA-1 round function showing the five working variables, rotations, and additions">

In this project, I put a lot of effort into keeping my program accurate and learned a lot about maintaining quality throughout a larger program. I added many debug functions throughout the program so I could manually check things like the input bytes, the number of blocks, the 32-bit words, and the message-length value. That made it much easier to figure out where something had gone wrong, especially because I could very easily compare my values with the FIPS 180-1 specification.

Overall, I think this project made me a lot more confident working with C, bitwise operations, and organizing larger programs. It felt very satisfying to comb through a technical specification and turn it into a real, working program. The project was tough, but it taught me how to take a large, seemingly daunting goal and break it up into smaller pieces that I could individually implement and test.
