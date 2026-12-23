---
title: "The Real Numbers From My First Steam Demo"
description: "Downloads, playtime, finish rate and wishlists from my first Steam demo, plus what the telemetry got me to change."
pubDate: 2026-12-23
tags: ["solo-dev", "steam", "demo", "telemetry", "indie"]
series: "round-2"
order: 3
draft: false
---

My first Steam demo has been out for six weeks. I've been posting pieces of the numbers on [Instagram](https://www.instagram.com/clara.makesgames/) along the way, so here they are in one place, with what I changed because of them and what I decided to do next.

(The game is [Refill](https://store.steampowered.com/app/5450540/Refill/), a quiet 2D game about filling a weekly pill organizer. The demo is free and covers the first three chapters.)

## The numbers

The demo went live on November 12, 2026. This is where it stands on December 23, 2026.

| | |
|---|---|
| Added the demo to their library | 1,246 |
| Opened it | 241 |
| Median playtime | 46 minutes |
| Finished it, of those who started playing | 49% |
| Wishlists | 239 |

The finish rate comes from the game's own telemetry, which covers 221 people who started playing with data sharing on. Everything else is from Steam.

About four in five people who picked up the demo have never opened it.

Once someone does open it, things look different. The playtime is the number I'm happiest with. The demo takes up to an hour, half of the players stay for 46 minutes or more, and about half reach the end. Two thirds of those finished in one sitting.

<figure>
  <img src="/images/demo-wishlists.png" alt="Steam's daily wishlist graph from October 22 to December 22, 2026, with a spike when the demo launched in mid November, a long quiet stretch, and a second spike on the last day." />
  <figcaption>Daily wishlists. The first spike is demo launch week. The last one is the day I posted that I'm launching anyway.</figcaption>
</figure>

## Finding where people got stuck

My Roblox games lost players and I never found out where or why, so every fix was a guess. This time the demo sends anonymous play data, and I can see where people get stuck and where they quit.

Before the demo I'd been worried about the slow parts, where time passes and you mostly watch. The data pointed at the pill organizer.

If you haven't played it, this is the core of the game. Each round is one week of her life. You read the labels, put each pill into the right days, and press the button on the side. If everything is where it should be, the lids close and the week goes by.

<figure>
  <img src="/images/demo-fill.gif" alt="Dropping one pill into each day of a seven day pill organizer, then the lids closing one by one." />
  <figcaption>One week, filled correctly.</figcaption>
</figure>

People made mistakes all over the demo, but two weeks stood out because the same players kept failing over and over.

### Case 1: the pill you don't take every day

In the second week you get vitamin D, which she takes every other day. The only pill before that went into all seven compartments. Most of the mistakes were vitamin D on the wrong days.

About a third of players got it wrong, which I was fine with. Getting it wrong once is how you learn to read the label. But 22 of 106 players failed three times or more.

### Case 2: the organizer gets a second row

In the eighth week she moves on to a bigger organizer. The top row is for mornings and the bottom row is for evenings, so now you have to get the time of day right as well. Almost every mistake here was a pill in the wrong row, and 19 of 85 players failed three times or more.

<figure>
  <img src="/images/demo-two-rows.gif" alt="A pill organizer with two rows, marked with a sun for morning and a moon for evening, with its lids closing." />
  <figcaption>Sun for morning, moon for evening. This one is from later in the chapter.</figcaption>
</figure>

Across the whole demo, 14% of players got stuck filling the organizer and closed the game right there.

## What I changed

The game was already telling people they'd made a mistake. The organizer made a dull sound, the compartments that wouldn't close shook a little, and so did the bottle that was causing the problem. Going by the data, that wasn't enough. People could tell something was wrong and still not know what.

I didn't want to make the puzzles easier or give the answer away on the first miss. So the game now says more each time you get it wrong.

1. **First try.** The lids come down, catch on the pill that shouldn't be there, and spring back open. The bottle it came from shakes.
2. **Second try.** The row of days on that bottle's label lights up.
3. **Third try.** The bottle comes up close, and its days light up one at a time together with the matching compartments. Then a card spells out the instructions in words.

<figure>
  <img src="/images/demo-hints.gif" alt="Three failed attempts in a row. The bottle shakes on the first, its label lights up on the second, and on the third the bottle fills the screen while the correct days are highlighted, followed by a card that says one every other morning." />
  <figcaption>The same mistake three times. Vitamin D is in every day, and it should be in every other day.</figcaption>
</figure>

I also added a tips button, the light bulb in the corner. It opens a few small cards that show what your hands can do, like sweeping a bottle across the days to fill them all at once. If you've been stuck for a while, it starts to glow.

<figure>
  <img src="/images/demo-tips.gif" alt="The light bulb button in the top right corner, and five animated tip cards: sweep to fill, sweep to pick up, take one out, right-click to read, and start over." />
  <figcaption>All five tip cards.</figcaption>
</figure>

The last card is for another new button, start over, which sends your pills back to their bottles. More than half of the players since then have used it.

The patch went out four days after launch. This is everyone who started before it, next to everyone who started after.

| | Before (113 players) | After (108 players) |
|---|---|---|
| Got stuck filling the organizer and quit | 14% | 6% |
| Case 1: failed three or more times | 21% | 9% |
| Case 2: failed three or more times | 22% | 10% |

All three dropped by more than half.

## Why I'm launching it

I'd set myself a goal of 2,000 wishlists before launching, and I have 239. Part of my plan for closing that gap was Steam's Next Fest in February 2027, and [Valve canceled it](https://www.shacknews.com/article/151510/steam-next-fest-feb-2027-canceled) at the end of November 2026. For a while I thought about stopping here and moving on to the next game.

What changed my mind was the rest of the numbers. A wishlist goal is about how many people know the game exists. It says very little about what happens once they're playing, and the demo had already answered that. Strangers with no reason to be nice to me are giving it 46 minutes, and half of them stay until the end. Of the players who reached the ending screen since I've been able to measure it properly, about one in six pressed the wishlist button there.

If people were dropping out after ten minutes, I'd stop. They aren't, so I'm finishing it.

I'm aiming for the end of January 2027. This is my first game on Steam, and I want to go through a real launch once, all the way, before I start the next one.

Once it's out, I'll share those numbers too, however they turn out.
