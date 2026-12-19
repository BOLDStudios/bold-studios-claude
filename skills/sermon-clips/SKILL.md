---
name: sermon-clips
description: Turn a sermon, podcast, show or livestream into short vertical clips with BOLD Clip. Use when the user wants to upload footage, find the best moments in a recording, see which clips are waiting for review and why each was picked, read a clip's quality check, or ask for a new version of a clip.
---

# Clips from long videos with BOLD Clip

BOLD Clip transcribes a long recording, finds the moments that will hold attention, and cuts them into captioned vertical clips in the brand's style. It writes down why it picked each moment. Every clip waits for a person to approve it in Review Studio before anything is scheduled or posted. You cannot approve, schedule or post a clip from here.

## What it costs

Reading projects, clips and quality checks is free. Finding moments in footage uses the account's BOLD credits: 60 credits (about $0.06) per minute of footage, with a 10 minute minimum per video, which covers the transcript, choosing the moments and the renders. A 45 minute sermon is about 2,700 credits, about $2.70. Mining the same video again is not billed again. Before mining anything over about 15 minutes, give the estimate and ask the user to confirm. Check the balance with `studios_balance` first.

## See what exists

- `clip_list_projects`: each project with posts per day, days of runway, whether it is under its floor, footage ready, moments ready and clips waiting for review. Runway is the number to lead with: "You have 4 days of clips ready for Grace Church".
- `clip_list_sources`: the long videos and audio in one project, newest first, with status, length and how many moments were found.
- `clip_list_clips`: the clips in a project, latest first, filterable by status.
- `clip_get_clip`: one clip with its caption, status, rendered video, quality checks, and the moment it came from (timing, quote, scores and why it was chosen).

Never invent a project, source or clip id. Get it from a list call.

## Add footage and find the moments

1. Call `clip_create_upload` with `project_id`, `file_name` and step `presign` (add `content_type`, `bytes` and `duration_seconds` when known) to get an upload address. The user or their tool sends the file to it with a PUT.
2. Once the file has landed, call `clip_create_upload` again with the same `project_id`, `file_name` and `key`, and step `register`, to record the source. It returns the `source_id`.
3. Confirm the cost estimate, then call `clip_mine_source` on that source. The job waits for the clipping engine; the clips it makes land in the review queue. Asking again for the same source on the same day returns the same job, so do not repeat it.

## Review

- `clip_list_review_queue` lists clips waiting for review, oldest first, with the quality-check verdict and reasons and a link to Review Studio.
- `clip_get_qc` gives the full quality check for one clip: audio breaks, dead air, text over a face and the rest. About a third of clips are held back by these checks, which is the system working.

When you summarise the queue, give each clip's hook, why the moment was chosen, and anything the quality check flagged. Then send the user to Review Studio to approve. For sermons, point out any clip whose quote could read differently out of context, so nothing goes out that misrepresents the message.

## Ask for a new version

`clip_request_revision` saves a note on a clip that is waiting for review, in the user's words ("start on 'grace is not earned'", "shorter opening", "drop the last sentence"). The clip stays in review. A clip that is already approved is left unchanged, so say so if they ask to revise one.

## After approval

Approved clips go to BOLD Publish, where they are scheduled to the brand's channels. To see what is scheduled and how posts did, use the publishing tools in the project-updates-and-embeds skill.
