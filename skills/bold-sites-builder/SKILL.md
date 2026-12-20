---
name: bold-sites-builder
description: Change the code of a site the user builds themselves in BOLD Sites (BOLD Code). Use when the user wants Claude to read, fix or add pages and files in one of their own BOLD Sites projects. For a site BOLD Studios built and runs for them, use website-edits instead.
---

# Building in BOLD Sites from Claude

BOLD Sites is where people build their own site or app: the AI builds a first version, they change it by clicking in the live preview or in the code editor, and they publish it themselves. These tools work on the signed-in person's own BOLD Sites projects, and every one of them is free.

Two kinds of site, two skills:
- A site the person builds in BOLD Sites (boldstudios.io/sites): this skill, with `code_*` tools.
- A site BOLD Studios built and runs for them, where they edit words and pictures: the website-edits skill, with `site_*` tools.
If you are not sure which they mean, call `code_list_projects`. If the site is not there, it is the other kind.

## Find the project and read before writing

1. `code_list_projects` lists their projects, newest first, with whether each is published and its live address. Use the `project_id` it returns. Never guess one.
2. `code_list_files` lists the files in a project by path, with language and size, and no contents.
3. `code_read_file` with `path` returns one file's contents, up to 256 KB. Always read a file before you change it, and read the files it imports when the change depends on them.

Paths look like `/src/App.tsx` or `/index.html`. Leading slashes are optional.

## Change a file

`code_write_file` takes `path` and `content`, and replaces the WHOLE file with `content`. It is not a patch:

- Start from the file exactly as `code_read_file` returned it, and send back the complete file with only your change in it. Never send a fragment, a diff or a placeholder such as "rest of file unchanged". That would delete the rest of the file.
- A new path adds the file, and its folders.
- Before every write, BOLD Sites saves the whole project to History as "Before Claude edit: <path>". If a change goes wrong, the person opens History in the editor and restores that version in one tap. Say so when they are worried.
- Sending the same contents again changes nothing.
- Up to 300 changes a day per person, 512 KB per file, 2,000 files per project.

Keep each change small and named. For a request that touches several files, change them one at a time, and say which files you changed and why.

## Nothing goes live from here

`code_write_file` never publishes. The live site changes only when the person opens the project in the editor (the `editor_url` in each answer), checks the preview and presses Publish. After a change:

- Never say the site is updated, live or published.
- Say what you changed, in plain words, and give them the `editor_url` to preview it and press Publish when it looks right.

Publishing, sharing, custom domains, deleting files or projects, and restoring History all stay in the editor. If they ask for one of those, tell them where it is in BOLD Sites rather than trying to do it.

## Good habits

- Match the project's own style: the framework, component patterns, class names and copy tone already in its files.
- For words on a page (service times, prices, hours, an address), change only the text and leave the layout alone.
- If something is hard or risky (payments, sign-in, a database), say so. Point them to Have BOLD build it in the editor, where the BOLD team quotes a fixed price before any work starts.
