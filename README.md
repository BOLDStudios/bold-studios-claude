# BOLD Studios for Claude

[![Set up in Claude](https://img.shields.io/badge/Set_up_in_Claude-FF1F9C?style=for-the-badge)](https://boldstudios.io/setup) [![Developer docs](https://img.shields.io/badge/Developer_docs-1b0a14?style=for-the-badge)](https://boldstudios.io/developers)

Run your BOLD Studios account from a conversation with Claude. This plugin connects Claude to your BOLD Studios account and adds skills that teach Claude how each BOLD product works, what each action costs, and which actions need your approval before they happen.

## What you can do

- **Email marketing (BOLD Send):** add and update contacts, build audiences, draft campaigns for your review, read campaign results, and handle unsubscribes.
- **E-signatures (BOLD Sign):** send documents and saved templates for signature with ordered signers, run public signing links, track who has signed, pull the audit trail, and void a request.
- **Scheduling (BOLD Calendar):** find real open times, take and cancel bookings, and put events on a calendar.
- **Website edits:** change the words, swap the pictures and show or hide sections on a site built by BOLD Studios, preview drafts, publish, and roll back.
- **Tracked links and QR codes:** create one tracked link per placement and compare scans.
- **Referral programs (BOLD Refer):** set up a program, add partners with their own links, record sales, and see what is owed.
- **Transcripts:** transcribe recordings and turn them into show notes, quotes, clips and captions.
- **Project updates, embeds and publishing:** announce updates to subscribers, manage embeds, and review social posts and engagement.
- **Daily planning (BOLD Clarity):** read your day, circle the one thing that matters, open the focus timer on it, log time you worked, and close the day with an evening review.
- **Video testimonials (BOLD Capture):** find approved customer, donor or member videos by label or date, see what is waiting for review, and change the prompt cards your widget asks, after you approve the words.
- **Clips (BOLD Clip):** upload a sermon, podcast or show, find the moments worth posting, read the review queue and quality checks, and ask for a new version of a clip. A person approves every clip before it posts.
- **Form protection (BOLD Form):** ask whether your website's forms are protected from spam, see what is missing and how each form is doing, and close the gaps after you approve the change.
- **Building your own site (BOLD Sites):** find your BOLD Sites projects, read their files, and change or add a file. Every change is saved to History first, and nothing is published until you press Publish in the editor.

## Example: BOLD Calendar in plain sentences

No code and no exact wording. Connect once, then type what you want the way you would say it to a person. Claude acts as you, so it can only see and change the calendars your account can.

| What you type | What happens |
| --- | --- |
| What calendars do I have? | Claude lists your calendars by name, so you can refer to them in the next request. |
| Make a calendar called Saturday Outreach. | A new calendar is created on your account and is ready for events and bookings. |
| What is on the outreach calendar next week? | Claude reads out every event on that calendar for those seven days. |
| Add a volunteer night to the outreach calendar on the 28th at 6pm. | The event is added at that time and shows up straight away in BOLD Calendar. |
| What times are free on my consultation calendar next Tuesday? | Claude lists the open times, worked out from your calendar, so a time already spoken for never appears. |
| Book Sam Lee into the first open half hour on Thursday afternoon. | Claude checks the free times, books the first one and tells you which time it took. |
| Who has booked with me this week? | Claude lists each booking with the person and the time. |
| Cancel the 3pm booking on Friday and tell me who it was. | Claude finds the booking, cancels it and tells you who it was for. |
| Move my Thursday 10am booking to Friday at 10. | Claude books the new time and cancels the old one. Those are two separate steps, so check its reply says both are done. |

Still done in BOLD Calendar itself, not from Claude:

- **Fill-in bench:** asking for a fill-in and answering one happen from the rota link your volunteers already use.
- **Payments:** set a price or a deposit on a booking type in BOLD Calendar, and people pay on the booking page. When Claude books someone in for you, nothing is charged.
- **Booking questions:** set them on each booking type in BOLD Calendar. Claude reads the answers when it lists your bookings, and a booking Claude makes itself skips them.

The same guide, kept current, is at [boldstudios.io/products/calendar/guide](https://boldstudios.io/products/calendar/guide).

## Example: a whole campaign from one conversation

Tell Claude what is happening, when, and the page people should open. It uses your calendar, your tracked links and BOLD Send, and everything it makes is a draft or a link. Nothing is sent, posted or spent.

| What you type | What happens |
| --- | --- |
| Set up a campaign for our community open day on Saturday, March 13. The page is https://example.org/open-day. We will share it by email, on a flyer and on Instagram. Drafts only. | Claude asks which calendar to use and puts the day on it, makes three tracked links (one for each place), writes the email and shows it to you, then writes the flyer and Instagram words with their own links in them. |
| That email is right. Save it for the Families list. | The email is saved in BOLD Send as a draft, with no date on it. You open BOLD Send, read it once more and start it. |
| How is the open day doing? Only read. | A week later, Claude finds the links by their titles, says how many people opened each one, and how the email did if it has gone out. |
| Where should I put my effort this week? | One place, and the number behind it. |
| What is waiting for my approval in BOLD Campaign? | For a campaign with ads, press and a team: what is stopping it, what is planned, promised and spent. Claude can read it. It cannot approve or launch it. |

That first message costs 12 cents of your BOLD balance: 1 for the calendar entry, 2 for each link and 5 for the email draft. Checking how it is going costs 1 cent for each link Claude reads.

To have the message written for you, fill in five boxes at [boldstudios.io/campaign-with-claude](https://boldstudios.io/campaign-with-claude) and paste what it gives you.

## Skills included

| Skill | Use it for |
| --- | --- |
| `bold-studios-getting-started` | Balance, usage, prices and error handling |
| `email-marketing` | BOLD Send contacts, lists and campaign drafts |
| `e-signatures` | BOLD Sign documents and audit trails |
| `scheduling` | Calendars, open times and bookings |
| `website-edits` | Draft, publish and roll back site content |
| `bold-sites-builder` | BOLD Sites: read your projects and change or add files, saved to History first |
| `tracked-links` | Short links and QR codes with scan stats |
| `referral-programs` | BOLD Refer programs, partners and payouts due |
| `transcripts` | Transcription and content repurposing |
| `project-updates-and-embeds` | Updates, embeds and social publishing |
| `daily-planning` | BOLD Clarity: the one thing, focus time and the evening review |
| `video-testimonials` | BOLD Capture: approved videos and the widget's prompt cards |
| `sermon-clips` | BOLD Clip: footage, moments, the review queue and revisions |
| `form-protection` | BOLD Form: is a form protected from spam, how it is doing, and closing the gaps |

## Install

The quickest way: open [boldstudios.io/setup](https://boldstudios.io/setup). It walks you through connecting Claude one step at a time and shows Claude answering a question about your own account before you leave the page.

- **Claude (web, desktop, mobile, Cowork):** add BOLD Studios from the directory under Customize, then connect the BOLD Studios connector on the plugin's Connectors tab and sign in with your BOLD Studios account.
- **Claude Code:** install the plugin from the directory with `/plugin`, then run `/mcp` to sign in.
- **Only the connector, without the skills:** in Claude Code, run the line below, then `/mcp` to sign in. In any other app that speaks MCP, add the same address.

  ```
  claude mcp add --transport http bold-studios https://boldstudios.io/api/v1/mcp
  ```

You need a BOLD Studios account. Create one free at [boldstudios.io](https://boldstudios.io).

## Pricing

The plugin is free. It uses your BOLD Studios account, which is free to start:

- Reading anything (your calendar, contacts, documents, results) costs nothing.
- A few actions cost a small amount from your BOLD balance, and only when they succeed. BOLD Sign, for example, is 10 cents an envelope sent through the API. Every price is in the getting-started skill and on [boldstudios.io/developers](https://boldstudios.io/developers).
- BOLD Send gives 2,000 free sends a month, then $1.00 per 1,000. BOLD Sign is free for 5 documents a month. Plans are at [boldstudios.io/plans](https://boldstudios.io/plans).

## What this plugin connects to and sends

The plugin contains skills (text instructions) and one connector reference. It runs no code on your computer.

- The connector talks only to `https://boldstudios.io/api/v1/mcp` over HTTPS, and only after you sign in and approve access.
- When Claude uses a BOLD Studios tool, it sends that tool's inputs (for example a contact's email, a document to sign, or a link destination) to your BOLD Studios account, and receives the result.
- Every tool acts on your own account only. Personal details in results are limited to what the action needs.
- Some actions cost a small amount from your BOLD balance, charged only when they succeed. Prices are listed in the getting-started skill and on the [developers page](https://boldstudios.io/developers).
- Actions that send, publish, delete or void something are presented to you for approval first.

## How a request works

1. You sign in on boldstudios.io and approve the connection. No key to copy: it uses OAuth 2.1 with PKCE, and each connection can be revoked on its own from the [developers page](https://boldstudios.io/developers).
2. You ask for something. Claude picks a tool. Each tool is labeled as reading, changing or not undoable, so Claude knows when to stop and show you first.
3. BOLD checks the connection, its permissions, its limits and your balance, and then does the work in your account.
4. A paid action is charged only after it succeeds. A failed request costs nothing.

## Privacy

BOLD Studios handles your data under its [privacy policy](https://boldstudios.io/legal/privacy). Terms of service: [boldstudios.io/legal/terms](https://boldstudios.io/legal/terms). The plugin itself stores nothing.

## Feedback and support

Tell us what worked, what did not, and what you want Claude to do next at [boldstudios.io/contact](https://boldstudios.io/contact). We read every note, and questions or problems go to the same place. Developer documentation: [boldstudios.io/developers](https://boldstudios.io/developers).

Made by BOLD Studios.
