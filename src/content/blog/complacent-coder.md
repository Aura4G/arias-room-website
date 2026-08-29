---
title: "Don't be a complacent coder!!"
description: "Speaking on the eye-opening feeling of coming back to old code having learnt more as a programmer."
pubDate: 2026-08-29
tags: ["Tech", "C++", "Discussion"]
---

This initiative I am going to undertake sprouted when I made a new youtube channel, primarily for the content refresh. You know how it gets when you've got a channel you've used and watched thousands of hours of content on for years, all those older subscriptions that don't quite fit you anymore popping up with videos that don't appeal to you anymore? I thought since I consume youtube during my hobbies, I ought to have more helpful and engaging videos to go with my activities.

I kickstarted my algorithm with a videos about C++ (really shows you what I'm really wrapped up in and what Sudoku-related project I've been keeping busy with), and a particular cluster of videos caught my attention; all centered around the review of code written by a developer claiming to have 20+ years of experience. It's made its rounds on the internet for the past year or so, so I feel no need to revive old bones and name names, especially since this little anecdote is not just about those videos, but about my coding capabilities (would call making it about me a selfish move, but you're literally on a website about me soooo...)

A critique viewers had to say about the video review was that the messy portions of the code, negating the notion of it is properly optimised or not, do not matter as, in this case, there is only one developer behind the project; if he has a base level of what he's written and what all of his "magic numbers" (as an example) mean, then it shouldn't matter how the code looks as the program runs fine regardless.

This criticism made me feel queasy. You're telling me you'd be fine looking back on work you made years ago and basically seeing it all as unintelligible? This issue is all the more pressing since in this context, the code being displayed for the public to see.

It was this insight that led me to question myself: "Well, how has MY code been holding up?" I've had way less experience than the youtuber and the video's subject (~1 year of C++ in particular), and I too have primarily contributed to codebases that have been solely developed by myself. That's when that queasy feeling became a pit of self-doubt in my gut.

I hadn't thought it such a problem when returning to develop sudokrazy; I came back, read all the comments and classes I had written and promptly got back to work! In my eyes, everything I had written was intuitive to the point where simply keeping in mind how I wanted to tackle the last problem I had left the videogame on was simple enough. But in a recent LinkedIn post I made, previewing Sudokrazy, I described my collection of classes and functions as an API... I felt it fitting to do so, as all class variables are cleanly encapsulated, and some classes see themselves becoming attributes of other larger classes to create different kinds of objects and structures in the game. But if I am eager to describe my videogame's system of classes as an "interface", keeping the project open source AND encouraging the modification and extension of my code to create more with what I've made, should I not design my codebase in such a way that is conducive to others picking it up and running with it too?

**I should.**

I shouldn't brush off -Wextra flagged notes just because the game runs fine. I shouldn't leave function calls with ambiguous magic numbers just because Intellisense specifies my parameters and arguments OR because I'm dead set on creating a clean document base for all of the code. I must use the skills I've accrued since that past phase to create cleaner code for future me. Even if I'm blowing the scope of the reach the game may have out of proportion, if nobody picks up modifying/reading the code, I should still show myself the passion and dedication to writing clean and robust programs. This is not to discredit a younger me, as I'm sure he was doing his best! I've had nothing but fun making Sudokrazy, so it was silly of me to think just getting A product out the gate as quickly as possible would be worth moving past all the experience and fun I'd gain making a program that stands the test of time. This is a commitment I think all programmers should make.

My thoughts on this are a bit messy I get that, it is 1am and I am moving tomorrow.

May just have to make a YouTube video going through all of my code and cleaning it up. Breaking my "pirate curse", so to speak hehehe.
