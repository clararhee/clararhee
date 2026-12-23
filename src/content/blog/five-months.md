---
title: "The Demo Took Five Months. I Wanted It to Take Three."
description: "My first 2D game, one room I made four times, and what happens when nobody is around to tell you it's done."
pubDate: 2026-12-23
tags: ["solo-dev", "steam", "gamedev", "indie"]
series: "round-2"
order: 1
draft: false
---

The [Refill](https://store.steampowered.com/app/5450540/Refill/) demo is out on Steam. I'd planned to make it in three months and it took five. This post is about where the other two went.

([Round one](/blog/two-games-four-months-66-cents/) was four months of Roblox, two games shipped and killed, $929 spent and 66 cents earned. This time the plan was a single game on Steam.)

## My first 2D game

Refill is a cozy game about sorting one woman's pills, week after week. Her pills change when her life does. Each new box hints at what's going on with her, and the game leaves it to you to notice.

I'd never made a 2D game before, and I'd never used Godot. The engine turned out not to matter much, because I barely touch it. AI does nearly all of that work. What felt unfamiliar was the art side, like how 2D assets get made and which things need to be their own image instead of part of the background. I learned most of that by making the same room over and over.

## I made the same room four times

You see her room at the start of every session, and it does a lot of the storytelling. The props change as her life changes, and there's no narrator to explain any of it.

I made the first chapter's room four times. It was my test room, so whenever I wanted to try a new approach I tried it there before moving on to the other chapters. Each time I was asking whether the room told her story clearly enough.

The first version was a single generated image, pale and a little empty. It didn't tell you much about who lived there, and because everything was painted into the background, nothing in the room could change later.

<figure>
  <img src="/images/ch1-v1.jpg" alt="The first version of the room: a pale watercolor bedroom with a bed, a shelf, a desk with a cardboard box, and a mini fridge." />
  <figcaption>Version one.</figcaption>
</figure>

The second version had the props and the warmth I wanted, but it also stopped reading as a dorm room. It looked like a small apartment someone had settled into, which is the wrong story for a nineteen-year-old in her first week of college.

<figure>
  <img src="/images/ch1-v2.png" alt="The second version: a warmer, denser room with a dining table, a hot plate, a kettle, a pennant, and photos taped to the wall." />
  <figcaption>Version two. It was supposed to be a dorm.</figcaption>
</figure>

For the third version I tried a different art style. It was cleaner than what I had, and I was hoping a simpler room would get the story across more clearly.

<figure>
  <img src="/images/ch1-v3.png" alt="The third version: a clean, simple room with a desk, a chair, a radiator, a metal bed frame, and a bare corkboard." />
  <figcaption>Version three, in a cleaner style.</figcaption>
</figure>

The fourth version is the one in the demo. It's a typical dorm room with two of everything, one side hers and the other her roommate's. You can tell it's a dorm right away, and seeing their things next to each other tells you something about both of them.

<figure>
  <img src="/images/ch1-v4.png" alt="The fourth version: a symmetrical dorm room with two beds, two desks with hutches, and a fridge and microwave under the window." />
  <figcaption>Version four, the one that shipped.</figcaption>
</figure>

## Friends and family played it early

The first real playtest was about two weeks in, and I kept putting builds in front of people every few weeks after that. It was the most useful thing I did in the whole five months.

They liked the filling from the start, so I knew the core was worth building on. They also got bored of it sooner than I did, because I'd been testing in short bursts and they were playing straight through. And they noticed the room changing without anyone pointing it out, which was the part I'd been most unsure about.

Hardly any of them struggled with the rules. The demo data later told a different story, and that's in the next post.

## Nobody tells you it's done

This was the hard part of working alone. Every time I redid the art, I had a good reason, which was that it would make the game better. Usually it did. But "this will make it better" is true of almost anything you could do to a game, and there was nobody next to me asking whether it was worth another three weeks.

On a team, someone asks. At Krafton that was often me, since I was the producer. On my own I was the one who wanted to redo the room and also the one who got to approve it, so it always got approved. Some of the extra two months was travel and ordinary life, but a lot of it went this way.

What got me to stop was realizing I couldn't answer the bigger question by myself. My friends and family liked the game, but they also like me. Before I put more months into it, I needed to know whether people who'd never heard of me would play it, and whether it was worth the time I was about to spend. Another version of the room wasn't going to tell me that.

So I decided the demo was ready to go out, and it went live on November 12, 2026. [The next post](/blog/demo-numbers/) is about what people did with it.
