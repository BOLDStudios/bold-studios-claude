---
name: website-edits
description: Edit the text and content of a website built by BOLD Studios. Use when the user wants to change words, headings, prices, hours, links or pictures on their BOLD site, show or hide a section, preview drafts, publish changes, or undo a change.
---

# Editing a BOLD Studios website

Changes go through drafts: save, review, then publish. Nothing reaches the live site until publish.

## The flow

1. `site_list_projects` to find the site. Confirm which one if there are several.
2. `site_status` to confirm it is live and editable.
3. `site_get_content` to read the editable fields and their current values. Only these fields can be changed through Claude. Each field's `kind` says what it is: `text` or `markdown` for words, `image` for a picture, `url` for a link, and `boolean` for a section the client can show or hide (its key ends in `.visible`).
4. Propose the exact before and after text for each field and get a yes.
5. `site_save_content` to save the drafts.
6. `site_publish` to make them live, only after the user approves.

## Pictures and sections

- **Swap a picture:** save a public `https://` image address to the `image` field. Ask the user for the image, or for a link to one they already host. Describe the new picture in your before-and-after so they know which one is going in.
- **Hide or show a section:** save `false` to hide it or `true` to show it on its `.visible` field, for example `home.testimonials.visible`. Hiding never deletes anything: the section and its words come straight back when it is shown again.
- A site only offers the pictures and sections its builder marked as editable. If the user wants a picture or section that is not in the list, that is a design change for the BOLD Studios team (an edit request at boldstudios.io), not something to save.

## Undo

- Drafts you do not want: `site_discard`.
- A published change that was wrong: `site_versions` to list what was published, then `site_rollback` to put an earlier version back. Confirm the version with the user first.

## Writing for the web

Keep headings short and specific. Keep the site's existing voice. Do not change legal text, prices or contact details unless the user asked for that exact change. New layouts, new sections and new pages are handled by the BOLD Studios team through an edit request at boldstudios.io; everything marked editable, words, pictures and which sections show, the user can change here.
