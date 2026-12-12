# TCF Canada study dashboard

A self-contained study tracker for going from A2 to NCLC 7 (B2) on TCF Canada by the end of March, with an optional C1 stage. No build step, no server, no dependencies: three static files.

| File | What's in it | Edit it for |
|---|---|---|
| `content.js` | The 68 grammar topics, full lessons and quizzes, the 24-week plan, writing and speaking tasks, dictation sentences | Almost every text change |
| `index.html` | Layout, styles, header text, rules panels, the Resources tab, and the app logic | Header wording, resources and links, colours |
| `README.md` | This file | |

## Making small changes

1. Open `content.js` (or `index.html`) in any text editor (VS Code is easiest).
2. Change the words only; keep quotes, commas and brackets as they are. The header comment in `content.js` lists the rules, for example: the first quiz option is always the correct one.
3. Save, then open `index.html` in your browser to check it. If the page goes blank, the last edit broke the syntax. Undo it, or open the browser console (Cmd+Option+J) to see which line.

Common edits:

- **Exam date or start date:** change it in the page itself (header, Dashboard tab). No file edit is needed.
- **A week's tasks:** `content.js`, section 3. One line per week, in order.
- **A topic's rule, example or quiz:** `content.js`, section 1. One line per topic.
- **Header title and intro:** `index.html`, search for `<h1>`.
- **Resources:** `index.html`, search for `RESOURCES`.

## Where your progress is saved

- **On claude.ai (the artifact):** saved to your Claude account and synced across devices.
- **On GitHub Pages or opened as a local file:** saved in that browser only (localStorage). Use **Study & error logs → Backup and restore** to download a backup regularly and to move progress between browsers. Clearing browser data erases it.

The read-aloud buttons use the browser's built-in French voice outside claude.ai. On a Mac, add a better one in System Settings → Accessibility → Spoken Content → System voice → Manage Voices → French.

## Publishing on GitHub Pages

```bash
git push -u origin main
```

Then, in the repository on GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root → Save**. After a minute or two the site is at `https://<your-username>.github.io/<repo-name>/`.

After any edit:

```bash
git add -A && git commit -m "Update content" && git push
```

GitHub Pages republishes automatically within a minute or two.

---

Rules, examples, quizzes and model answers were written for practice and are not official TCF material. Check score tables against IRCC's official page before booking.
