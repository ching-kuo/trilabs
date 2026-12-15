---
title: "How to Use Claude to Check Your Garmin Training Against Your Plan"
slug: garmin-py-ai-training-analysis
description: "After a 93 km ride, all three interval averages hit the target, yet I spent only 42–50% of each set inside the zone. Here's how I use garmin-py to let Claude read my Garmin data, check it against the plan, and write up the report for my coach."
date: 2026-12-14
categories: ["Training", "Tools"]
tags: ["Garmin", "garmin-py", "Data Analysis", "MCP", "AI", "Training", "Power", "TrainingPeaks"]
image: cover.webp
imageCaption: "Outside, with wind and small rises, holding power inside a zone the way a trainer does is harder than it sounds."
---

After an interval ride, my note to my coach in TrainingPeaks used to be one line: "Hit all three sets, stopped at a red light in set 2." Garmin auto-laps every 5 km by default, which doesn't line up with intervals, so looking any closer meant dragging through charts in Garmin Connect one section at a time.

After this 93 km ride on December 12, I was going to write the same thing. Then I had Claude run the numbers on my Garmin data: all three set averages hit the target, but I spent only about half the time inside the coach's 140–160 W.

This post shows how I let Claude read my Garmin Connect data directly and write up the report for my coach while it's at it. I use [garmin-py](https://github.com/ching-kuo/garmin-py), a tool I wrote (I used to have Claude pull data from Strava, and switched after my Strava subscription ran out). The first half covers how to do it; the second half looks at what it found on this ride.

## How to check a ride against the plan with AI: five steps

### 1. Let the AI read your Garmin data

First, the AI needs to read your Garmin Connect data directly, without you exporting files or pasting screenshots. I use garmin-py, a tool I wrote. Once it's installed, Claude can pull the activity list, laps, and power, heart rate, and cadence on its own.

Up front: it currently needs **Python 3.12 or later** on your computer, which is a bit of a hurdle if you've never set anything like that up. I use **Claude Desktop**, and the steps are:

1. Install [Claude Desktop](https://claude.ai/download) and [Python 3.12 or later](https://www.python.org/downloads/)
2. Go to the [latest garmin-py release](https://github.com/ching-kuo/garmin-py/releases/latest) and download `garmin-py-<version>.mcpb` under Assets
3. Double-click to open it with Claude Desktop (if nothing happens, drag the file into Claude Desktop's Settings → Extensions), and enter your Garmin Connect email and password in the window that appears. The first launch goes online to install what it needs, so give it a moment. They're stored in your computer's keychain and never show up in the conversation
4. Start a new conversation and ask "list the date and distance of my last three rides." If it matches Garmin Connect, you're connected. If you have two-step verification on, Claude asks for the code the first time

### 2. Paste the plan and add what you remember

Paste your coach's plan into Claude as is; it doesn't need any special format. The important part is adding what the data can't tell on its own: which set started late, where you stopped, and whether a stop was a red light or a bathroom break. For example:

> Here's today's plan from my coach: (paste the plan). Set 2 started a minute late, and I stopped for the bathroom around 50 minutes and around 2:30. Pull today's ride and check whether I followed the plan.

garmin-py can also read plans that TrainingPeaks syncs to the Garmin calendar, so you can ask Claude to fetch the plan itself and skip the pasting.

### 3. Make sure it looks at per-second data

This is the most important step. This time, Claude first pulled the laps and found they were 5 km auto-laps that didn't line up with the intervals. The next dataset had roughly one sample every 2 minutes, and all three sets landed inside 140–160 W. Looked great. Only after it read the raw per-second file Garmin records (the FIT file) did it show that each set was in the zone only about half the time.

Claude dug down on its own this time. If it stops at the coarse data, just say: "Download the original FIT file and use the per-second data to calculate how much of each set was inside the zone. First list each set's start and end times and any stops so I can check them." That last part lets you confirm it split the segments the way you actually rode them.

Parsing the FIT file means Claude has to run code itself (the "Ran a command" lines in the screenshot). garmin-py saves downloaded files to the `Downloads/garmin-py` folder on your computer by default, so you need to give Claude read access to that folder before it can open them. Also, if you turn on garmin-py's Read-only mode, downloading original files is switched off too, and this step won't work.

{{< figure src="claude-garmin-mcp.webp" alt="Claude Desktop conversation where, after the coach's plan is pasted in, Claude reads the activity and per-second data through garmin-py" caption="I pasted the coach's plan into Claude. It pulled the laps first, noticed they were 5 km auto-laps, then went and fetched the per-second data on its own." >}}

### 4. Ask follow-ups from different angles

After the first pass, what I find most convenient is that you can keep asking. If you want a different angle, you ask one question instead of reorganizing the data yourself. This time I asked three:

- "The range I actually aim for in my head is 145–165 W. Recalculate with that."
- "Which numbers should I have on my head unit's main screen while riding?"
- "How should I handle red lights, turns, and bathroom stops?"

### 5. Turn it into a report for your coach

Finally, ask Claude to turn the results into a note you can paste into TrainingPeaks: the numbers for each segment, how they differ from the plan, and anything unusual. The full analysis was too long, so this is all I ended up pasting:

```
Ride notes, Sat Dec 12 (93 km, 3:06, avg 136 W, NP 140 W, 1,491 kJ)

Hour 1 (easy): 131 W avg, HR 135. On target. A few short surges of 250-270 W early.

Set 1 (1:00-1:20): 153 W avg, NP 154, HR 143 (max 150). Steady, second half 155 W with little variation.
Easy 1: 126 W, HR 133.

Set 2 (1:31-1:53): 152 W avg, NP 157, HR 143 (max 154). Two red lights at about 1:42 (56 s) and 1:44 (21 s). Restart surged to 317 W. 150 W before the stops, 159 W after.
Easy 2: 125 W, HR 135.

Set 3 (2:03-2:24): 150 W avg, NP 151, HR 146 (max 156). Felt a bit harder, HR drifted 145 to 148 at the same power.
Easy 3: 124 W, HR 136.

Wind down: 126 W, HR 137, finished easy.

Notes
- Averages were mid-band, but I only spent 42-50% of each set inside 140-160 W.
- Efficiency (W per bpm) went 1.07 in set 1 to 1.02 in set 3, about 5% drift.
- Best 20 min: 154 W. Zero zone 4 time.
```

By my old habit, this would have been the one line from the top of the post. Now my coach gets a report with numbers and reasons, which gives a better basis for adjusting the next plan.

## Example: what it found on a 3-hour interval ride

### The coach's plan

| Time | Content | Target |
| --- | --- | --- |
| 0:00–1:00 | Easy + Steady | About 130 W, "low intensity, almost boring" |
| 1:00–2:30 | 20 on / 10 off × 3 | On 140–160 W, off about 120 W |
| Remaining | Medium easy cool-down | About 130 W, tapering down |

My coach stressed two things: we're chasing steady power, not speed, and I should keep pedaling and avoid big surges. On the day, set 2 started a minute late (1:31–1:53) and set 3 ran 2:03–2:24. Both had pauses in the middle, and I extended them myself to make up the time, so they ran 22 and 21 minutes. Time when the head unit auto-paused isn't counted in the numbers below.

### My averages were on target, but I spent only half the time in range

NP (Normalized Power) converts an up-and-down ride into "the steady power it was equivalent to"; the closer it is to average power, the smoother the ride.

| Set | Avg power (W) | NP (W) | Per-second in 140–160 W | HR avg / max |
| --- | --- | --- | --- | --- |
| Set 1 | 153 | 154 | 50% | 143 / 150 |
| Set 2 | 152 | 157 | 43% | 143 / 154 |
| Set 3 | 150 | 151 | 42% | 146 / 156 |

{{< interval-power >}}

All three set averages were 150–153 W, right in the middle of the zone, and AP and NP were only 1–5 W apart. Looking only at each set's average power and NP, I'd have thought this ride was pretty steady and exactly on plan. Broken down by the second, though, each set spent only 42–50% of its time in 140–160 W, with roughly a third above 160 W. While riding, I honestly felt I was working hard to hold the prescribed power. Seeing the numbers, it didn't go as well as I thought.

Of course, outside there's wind and terrain, so you can't hold power the way ERG mode does on a trainer. Still, this is something I need to practice. Put simply, my average power was in range, but I spent about half of each interval outside it.

### Other findings

- **Looking at 30-second averages**: keeping the coach's 140–160 W but replacing each second's power with the average of the previous 30 seconds (which filters out the momentary swings of each pedal stroke), time in the zone goes from 50%, 43%, and 42% to 78%, 67%, and 64%. That doesn't mean the ride was steadier; averaged numbers naturally land in a range more often
- **Set 3 started soft**: its first 5 minutes averaged only 142 W before settling at 150–152 W
- **Set 2 was chopped up by red lights**: I stopped for 56 and 21 seconds at 1:42 and 1:44, and the restart spiked to 317 W. After the stops I rode 159 W, the hardest stretch of the ride, probably me subconsciously trying to make up for lost time
- **Not many surges, but in the wrong places**: 27 surges at or above 250 W across the ride. Heart rate didn't show an obvious response, but repeated surges still cost extra energy
- **Some heart rate drift**: set 1 averaged 153 W at 143 bpm, set 3 averaged 150 W at 146 bpm, so power dropped a little while heart rate went up 3 beats; in watts per heartbeat, that's about a 5% drop. Heart rate never reached my own Z4

### How I'll ride next time

- **Watch 30-second power on the main screen**: I ride with 3-second power, and Claude's view was that it's too jumpy for 20-minute intervals and keeps you chasing the number. Next time I plan to put 30-second power, lap average power, lap time, heart rate, and cadence on the main screen, move 3-second power to a second page, and run the same analysis afterward to see if it's steadier
- **Turn off 5 km auto-lap and press lap for each set**: press it at the start and end of each set, so lap average power covers only that set and there's no matching up times afterward. If a set has a red light in it, check separately how long the stop was
- **Put intervals on roads where you won't stop**: put known lights in the rest periods. At a red light, coast and shift down early, then take 10–15 seconds to build back to target power instead of standing up to sprint
- **Make up time after stops over 30 seconds**: 30 seconds or less counts toward the set; over that, extend the set to a full 20 minutes and tell the coach in TrainingPeaks
- **Aim for about 150 W and adjust by lap**: I aimed for 145–165 W this time because I rode too low last time, and ended up above 160 W about a third of the time. Next time I'll press lap at the start of each set, adjust based on that set's AP/NP as I ride, and aim for around 150 W, the middle of the coach's zone. I'll also start set 3 in one gear harder than the rest period to get into the zone right away
- **Hold back more in the first hour**: there were a few small surges of 250–270 W early on. This hour is supposed to be "almost boring," so 125–130 W is enough

## The tool behind it: garmin-py

A quick note on the tool. [garmin-py](https://github.com/ching-kuo/garmin-py) is an open-source tool I wrote that lets AI assistants like Claude read Garmin Connect data directly. Besides per-second power, heart rate, and cadence from activities, it can read heart rate zones, FTP, sleep, HRV, and the Garmin calendar workouts synced from TrainingPeaks. It can also create workouts and download original activity files.

When I started using Claude in March this year, I wanted to bring my Garmin data in. My first test in April only pulled the activity list and heart rate zones. In May I tried creating a workout from Claude and scheduling it on the calendar. Later, I used it to look into a single question: why climbing felt easier than riding on the flat. This ride was the first time I used it for a full "plan vs actual" comparison.

### Turning it into a dashboard

Besides checking rides against the plan, you can ask Claude to turn a stretch of data into a one-page dashboard. Lots of people in the community have been sharing these lately, so I had Claude use garmin-py to pull my last 28 days of training volume, sleep score, HRV and resting heart rate into a single HTML page. If you want to try it, you can ask something like:

> Use garmin-py to pull my activities, sleep score, HRV and resting heart rate for the last 28 days and build a one-page HTML dashboard. Also add a recovery-only view that's easy to screenshot and share.

{{< figure src="recovery-dashboard.webp" alt="Dark 28-day training dashboard screenshot showing, from top to bottom, trend lines for sleep score, HRV (7-day average and nightly) and resting heart rate" caption="A 28-day dashboard Claude built from garmin-py data. This is the recovery view, made for screenshots." >}}

Days with missing data are marked "No data" (sleep and HRV for 12/15 hadn't synced yet) instead of being filled in. Still, check the numbers against Garmin Connect before you share.

### What's good and what's limited

**Good**

- **The plan works as plain text**: paste it as is, add "set 2 started a minute late," and Claude can split the segments itself
- **You can keep digging**: from laps all the way to the raw per-second file. This time Claude fetched the original FIT file on its own, but I still checked how many data points it used
- **No third-party subscription needed**: the data comes straight from Garmin Connect, so an expired Strava subscription doesn't matter

**Limited**

- **The analysis is only as good as the context you give**: the data can't tell whether a stop was "planned" or "accidental," so you have to tell Claude
- **It's an analysis tool, not a coach**: garmin-py only provides numbers, and whether to change the plan is still a conversation with your coach
- **It currently runs on a computer**: garmin-py runs on your own machine, so you can't ask it from your phone yet

### For engineers

If you already use an AI tool that can operate your computer, you can also paste <https://github.com/ching-kuo/garmin-py> into it and ask it to "install this following the README and connect it to my Garmin," and let it run the setup.

With Claude Code:

```bash
uv tool install "garmin-py[mcp]"
garmin-cli login
claude mcp add --transport stdio garmin -- garmin-cli mcp-server
```

If you only want the CLI, `pip install garmin-py` gives you `garmin-cli`, with table, JSON, and CSV output. The README has the full command list, so I won't repeat it here.

If you're not comfortable letting AI touch your Garmin calendar yet, use `garmin-cli mcp-server --read-only` or turn on Read-only mode in the Claude Desktop extension settings, and write features like creating workouts or deleting activities won't be available. Downloading original activity files counts as a write feature too, so step 3 above won't work with it on.

## Wrapping up

The biggest takeaway wasn't the tool itself. It was that "average power in the zone" and "power held in the zone" are two different things. From the Garmin Connect and Strava summaries alone, you can't really tell how well a plan was executed. You need the per-second data to see how much time was actually in the zone and where it drifted.

If you have a coach and feel it's a shame that your reports only say "done," try handing your data to an AI. The key is to give it the plan and whatever you remember about the ride, and to always look at the finest data before drawing conclusions.

## Reference

- garmin-py (GitHub): <https://github.com/ching-kuo/garmin-py>
- garmin-py (PyPI): <https://pypi.org/project/garmin-py/>
- python-garminconnect: <https://github.com/cyberjunky/python-garminconnect>
