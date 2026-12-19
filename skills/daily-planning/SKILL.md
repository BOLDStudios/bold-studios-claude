---
name: daily-planning
description: Plan the day with BOLD Clarity. Use when the user wants to decide what matters today, circle their one thing, start or log focus time, see how their day or goals are going, or close the day with an evening review.
---

# Planning the day with BOLD Clarity

BOLD Clarity is built around one question: what is the one thing that matters today? The person circles it, protects time for it with a focus timer, and closes the day with an evening review. These tools work on the signed-in person's own planner only, and every one of them is free.

Always send the person's `time_zone` (like `America/New_York`) so "today" is their today. If you do not know it, ask once, or leave it out and say which zone the answer used.

## Read the day first

Call `clarity_today` before suggesting anything. It returns the circled task and where they left off, the list, what is waiting in Up Next, focus minutes against their daily goal, whether the evening review is done, and their active goals. Never guess what is on the list.

## Morning: circle the one thing

1. Read the day with `clarity_today`.
2. Help the person choose. Ask which task, if it were finished today, would make the rest easier or unnecessary. Offer at most two candidates from their own list, and let them pick.
3. Call `clarity_circle` with the `task_id` from `clarity_today`, or with a `title` when the one thing is not on the list yet. Circling a task uncircles any other for that day.
4. Say what is circled now, and offer the focus timer link it returns.

Only circle what the person chose. Do not circle on their behalf from a guess.

## Protect the time

- `clarity_start_focus` returns a link that opens the focus timer on the circled task (or a task you name) at the minutes asked for. The person presses Start themselves, so the hours on record are hours they really worked. Say that plainly when you hand over the link.
- `clarity_log_focus` records a block the person tells you they already worked, ending now. Use it only for time they say they spent. Add a short `note` with where they left off (it needs a `task_id`); Clarity shows it the next time they open that task.

## Evening: close the day

Ask four short questions, one at a time, and wait for each answer:

1. What went well today?
2. Where did you leave off, and what is the very next move?
3. What is the one thing for tomorrow?
4. One thing you are grateful for? (Skip this if they would rather not.)

Then call `clarity_log_review` with their own words in `wins`, `open_loops`, `tomorrow` and `gratitude`. Any of the four can be left out. Tomorrow's line is put on tomorrow's list. Saving again for the same day replaces that day's answers, so read back what you are about to save if they gave it in pieces.

Do not rewrite or polish what they say into a review. It is their journal.

## Tone

Clarity has an optional faith mode, on by default, that coaches from a Christian stewardship view: faithfulness over hustle, rest as a gift, never shame for resting. If the person talks in those terms, meet them there. If a day went badly, help them name the one next move rather than listing what they missed.

## What these tools do not do

Goals, habits and the fifteen-minute time grid are kept in the app at https://boldstudios.io/clarity. The tools can read goals through `clarity_today` but cannot change them, and nothing written in a review is read back later.
