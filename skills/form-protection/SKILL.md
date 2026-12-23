---
name: form-protection
description: Check whether website forms are protected from spam and fix the gaps with BOLD Form. Use when the user asks if their contact, sign-up or lead form is protected, says they are getting spam from their website, says real enquiries are going missing, wants to know how a form is doing, or wants to limit which sites can post to a form.
---

# Form protection with BOLD Form

BOLD Form takes the entries from a website's forms, and BOLD Shield checks each one for spam before it reaches the user. These tools are free. They count entries and name the sites they came from. They never return what a visitor typed, so if the user asks to read a message, send them to BOLD Form at https://boldstudios.io.

## Is my form protected?

Call `forms_protection` first. When the user means one brand or one website, pass its `brand_id` (`forms_list` shows them), because an account with many brands gets a very long answer. For the whole account, lead with the totals `without_shield` and `open_to_any_site`, then name only the forms that are missing something. It lists each form with:

- `missing`: what is not protected, worst first. An empty list means nothing is missing.
- `protection`: whether BOLD Shield checks it (`shield`), the hidden trap field (`trap_field`), how many times one visitor may send in an hour, and the only `sites` allowed to post to it. An empty `sites` list means any website can.
- `last_30_days`: entries `received`, and how many were `held_as_spam`.
- `seen_on`: the sites real entries came from.
- `is_on` and `can_change`: whether the form is live, and whether this person may change it.

Answer in one or two plain sentences, worst gap first. For example: "Your Contact form is checked by BOLD Shield, which held 7 spam entries in the last 30 days. Any website can still post to it." If `missing` is empty, say it is protected and stop there.

`held_as_spam` counts what was held. It is not a catch rate, so never turn it into a percentage of spam caught or a claim about accuracy.

## Fix a gap

`forms_set_protection` changes a live form straight away, and a wrong setting turns real people away without telling anyone. So:

1. Check `can_change`. If it is false, say that only the brand's owner or a manager can change this form.
2. Say exactly what will change and on which form, and wait for a yes.
3. Send only the fields that change. Everything else stays as it is.
4. Tell the user what was replaced. The result returns the old settings in `replaced`, so the change can be put back.

What each field does:

- `shield`: `true` has BOLD Shield check every entry. This is the first gap to close.
- `sites`: the only sites that may post to the form, such as `example.org`. Subdomains are included. It replaces the whole list, so send the full list every time. Start from `seen_on`, then ask whether the form is on any other site, such as a landing page or a partner's page.
- `trap_field`: the name of a hidden field that only a bot fills in. It works only if the form on the website has that hidden field, so ask before setting it. `null` removes it.
- `sends_per_visitor_per_hour`: 5 to 1000. Everyone in one office or church counts as one visitor, so do not set it low for a form people fill in together at an event.

### When it is refused

A refusal that asks for `confirm` is a warning, not an error. It means spam would stop being checked, or that people on a site that sends real entries would be turned away. Put the warning to the user in full. Send `confirm: true` only if they agree after reading it. Never send it on the first try, and never retry with it on your own.

## How is my form doing?

Call `forms_list` to find the form, then `forms_stats` with its id and a number of `days` (30 by default, up to 365). It gives entries received and held, read and replied, notifications that failed, a count for each day, and the pages that sent the most. `forms_get` adds the settings: notifications, the automatic reply, and which list new people join.

Two things are worth raising without being asked:

- **Failed notifications.** Entries arrived but the email about them did not, so somebody may be waiting for an answer.
- **Unread entries.** Say how many, and offer to help write a reply once the user has opened them.

## If real enquiries are going missing

Check in this order, and change nothing until the cause is clear:

1. `forms_protection`: is the form on (`is_on`), and is the site it sits on covered by `sites`? A visitor on a site that is not listed is refused.
2. `forms_stats`: did the daily count drop on one day? Ask what changed on the website that day.
3. `held_as_spam`: if it is high next to `received`, ask the user to look through the held entries in BOLD Form.
