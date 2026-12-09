---
tags: [AI, Data, Claude, Experiments]
---

# From FASTag to Finish Line: Gamifying Your Travel Data

*Originally published on [LinkedIn](https://www.linkedin.com/posts/gamify-the-data-to-visualize-it-ugcPost-7413525562498994176-aP-g/) on January 4, 2026.*

I wanted to analyze my 4 wheeler's Fastag data in terms of a data story. My travel patterns using my 4-wheeler are fairly similar so when I presented my 6-months Fastag data to LLMs they could not come up with any novel insights which created any magic moment for me. I would still give a shout out to Gemini, Claude and ChatGPT the way they came up with data story when asked to come up with novel data visualizations and narrative for the same, but they are not worth sharing here.

Having tried my left brain, was curious to see what right brain can do here. To please a child within me, I decided to gamify this and challenged Google Gemini first to create a 1990s Arcade Racing Game visualization for my travel/toll data. As usual before asking it to produce the outcome I shared lot of my ideas, incorporated its suggestions, brainstormed on how I would want it to look like. Having finalized the plot, asked Gemini to take a crack at it and after 2-3 iterations it didn't disappoint me but it wasn't close to my expectations. Gemini wrote python code to create an animation which wasn't bad at all but it wasn't what I was imagining it to be.

So, I switched to Claude and asked it to build on top of where Gemini stopped and somehow Claude continues to impress me as it generates top class artifacts in very few iterations. The first iteration output itself was so impressive that I was almost about to stop there but then asked how it will improve it further and all the suggestions it came up with were too enticing to ignore so I went ahead with one more iteration and we were done. Claude wrote tsx (TS+JSX) to create the marvelous game style animation of the data that I was looking for.

I used same prompt to see what magic ChatGPT can create but it disappointed me and was no way comparable to what Gemini and Claude could create. ChatGPT outputted html, while it was functional, but it would have taken both of us a lot of iterations to make it completely work so I didn't go ahead that path.

While there is no limit to what more can be done here but I was pleased with this output. Amount of thoughts and details to show every piece of information in the data is truly amazing and Claude is really awesome to get this working.

## Play it

The LinkedIn version of this post had a screen recording. Here you get the game itself, running on my real six months of FASTag data. Press Play, turn the sound on, and open Stats to see the achievements.

<iframe src="/fastag-arcade/" title="FASTag Arcade: six months of tolls as a 90s racing game" style="width:100%;height:760px;border:0;border-radius:8px;" loading="lazy"></iframe>

[Open it full screen](/fastag-arcade/)

## The prompt

If you want to try this for your own data below is the prompt. Hope this reproduces the same output as what I experienced. Do we have term like reproducible prompts or am I the first one to coin it :D ?

```
Create a 1990s Arcade Racing Game visualization for my travel/toll data with these specifications:

VISUAL STYLE:
- Pseudo-3D perspective racing game (16-bit retro aesthetic)
- Vanishing point road with scaling objects moving toward viewer
- Day/night cycle based on timestamps
- Environment changes based on location patterns:
  * Urban: malls, cities (buildings with lit windows)
  * Mountains: ghats, hill stations (pine trees, rocks, mountain ranges)
  * Coastal: beaches, sea links (palm trees, ocean views)
  * Highway: expressways (regular trees, open road)

DATA VISUALIZATION:
- Display cumulative total as a glowing "High Score" counter at top
- Show date/time in neon-green retro digital font
- Display stage/route names as banners (e.g., "MUMBAI-PUNE EXPRESS", "CITY SHOPPING RUN")
- Flash toll/parking amounts in bold red when checkpoints are reached
- Speed up during time gaps between data points
- Slow down and increase car vibration when approaching checkpoints

INTERACTIVITY:
- Play/Pause/Reset controls
- Speed slider (0.5x to 3x for fast-forwarding)
- Timeline scrubber to jump to any checkpoint
- Car color customization picker

ENHANCEMENTS TO INCLUDE:
1. Particle Effects:
   - Coin bursts when passing toll booths
   - Exhaust smoke trailing the car
   - Speed lines during fast travel
   - Dust clouds on acceleration

2. Achievement System:
   - Speed Demon: 3+ tolls in one day
   - Night Rider: Travel after midnight
   - Mall Crawler: Visit all unique malls
   - Mountain Master: Cross mountain passes
   - Big Spender: Single toll over ₹200
   - Century Club: Total spent milestones
   - Monsoon Warrior: Travel during rainy season
   - Come up with other options depending on the data provided

3. Statistics Panel (toggle-able):
   - Total amount spent
   - Total number of trips
   - Most expensive toll
   - Favorite route
   - Busiest month
   - Number of night trips

4. Retro Sound Effects (using Web Audio API):
   - "Ka-ching!" sound on toll payment
   - Achievement unlock chime
   - Engine rumble effect
   - Visual "BEEP" indicators for muted mode

5. Weather & Atmospheric Effects:
   - Rain during monsoon months (July-September)
   - Fog in mountain areas
   - Heat shimmer for daytime highway
   - Moving clouds across the sky

6. Rich Background Elements:
   - Sun with animated rays (daytime)
   - Moon with stars (nighttime)
   - Buildings with randomly lit windows (urban)
   - Layered mountain ranges (mountain)
   - Palm trees (coastal)
   - Pine trees and rocks (mountain)
   - Moving clouds
   - come up with other options based on the data

7. Mini Visual Details:
   - Car shadow
   - Car shine/highlight
   - Road markings that scroll
   - Side barriers
   - Alternating road surface pattern

CRITICAL: Stop ALL animations when paused or when data points are exhausted.

MY DATA:
[Paste your CSV data below]

Your data should be in CSV format with these columns:
Date Time, Activity Type, Location/Description, Credit Amount, Debit Amount

Example:
01-01-2025 10:30:00,Trip,Highway Toll Plaza,0.00,150.00
```
