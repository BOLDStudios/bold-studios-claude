---
name: video-testimonials
description: Find and use approved video testimonials with BOLD Capture, and change what a Capture widget asks people. Use when the user wants a customer, donor or member video for a page, appeal, email or post, asks how many videos are waiting for review, or wants new prompt cards for their testimonial widget.
---

# Video testimonials with BOLD Capture

BOLD Capture asks a happy customer, donor or member to record a short video right after a good moment, with a signed release and an 18-or-older confirmation before the camera opens. A person on the user's team approves every video on a private review screen. These tools are free.

## See the widgets

Call `capture_list_widgets` first. For each site it shows the invitation people see, the prompt cards they read while recording, how many videos are waiting for review, how many are approved, and whether this person may change what the widget asks. Use the `widget` value it returns in the other calls when there is more than one.

## Find approved videos

Call `capture_list_testimonials` to get approved videos only, newest approval first. Narrow it with:

- `tag` for a label such as `Front desk` (exact label, any case);
- `since` and `until` for the days they were recorded (UTC dates);
- `limit` up to 50.

Each result has a first name, the length, the reviewer's note and a link to watch it. The link works for 15 minutes, so give it to the user to watch now, and tell them it expires. Do not paste it into a page, email or document: use the video's place on their site's testimonial wall instead.

Videos waiting for review, rejected or withdrawn are never returned. If the user asks for one of those, tell them to open the review screen at https://boldstudios.io/capture. Approving, rejecting and withdrawing a video happen only there, after a person has watched it. You cannot approve a video.

When the user is writing something (a page, an appeal, an email), suggest the testimonial whose reviewer note fits the point being made, and quote only what the note says. Never invent what someone said in a video you have not seen.

## Change what the widget asks

`capture_set_prompt` changes the widget for the next person who sees it. Real customers see this, so:

1. Draft the change and show the user the exact words first.
2. Prompt cards: three to five, each up to 140 characters, each shown for 5 to 30 seconds (12 by default). Write them as one plain question a person can answer out loud, such as "What was it like before you came to us?" or "What changed for your family?".
3. The invitation has a `title` (80 characters), a `body` (240), a `button` that starts recording and a `decline` button (40 each). Any part can be sent alone.
4. Only call `capture_set_prompt` after the user says yes to those words. It returns what was replaced, so you can tell them what changed.

The first card, where the person says their first name and agrees on camera to the video being shared, is fixed and cannot be changed or removed.

### Starting points

- Service business: what brought you in today; what was the visit like; what would you tell a friend.
- Nonprofit donor: why you give; a moment you saw your gift at work; what you would say to someone thinking of giving.
- Church or ministry: what this church has meant to you; a moment God met you here; what you would say to someone visiting for the first time.
- Course student: where you were before the course; the one thing that clicked; what you can do now.
