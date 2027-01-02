# Casing Tracker

A case-interview practice tracker that runs as a Claude artifact. Log every case you give or get, keep notes and section timers, present exhibits to a partner, and see where you're weakest across case types and sections.

This repository holds a **blank copy**. It has no one's logs, notes or casebook files.

## What's in it

| File | What it is |
|---|---|
| `casing-tracker.html` | The tracker. One self-contained page. |
| `.github/ISSUE_TEMPLATE/feedback.md` | The form for sending feedback. |

## What you need

- A Claude account on claude.ai. Logging and the Claude features run inside an artifact, so the page won't work if you open the file straight from your computer.
- Optional: your own copies of the casebook PDFs the tracker names (Compiled Case Book, Columbia 2025-26, Ross 2026, Wharton 2023-24, Duke Fuqua 2024-25, Kellogg 2024). Without them you can still log cases and use the dashboard. With them you can open a case's slides and exhibits from inside the tracker.

## Set it up

1. **Download the tracker.** Open `casing-tracker.html` above, click **Download raw file**, and save it.
2. **Start a new chat** on [claude.ai](https://claude.ai).
3. **Attach the file** to the chat.
4. **Paste this message and send it:**
   > Publish this file as an artifact for me, with the capabilities listed in its first comment.
5. **Open the tracker.** Claude replies with a card that links to your new artifact. Open it.
6. **Allow access when asked.** The first time you log a case or use a Claude feature, the page asks for permission to save data and to ask Claude. Allow it.
7. **Load your casebooks (optional).** On **Case Index**, press **Load the PDF** and pick any of the casebook PDFs you own (you can pick several at once). They stay private to you.
8. **Log your first case.** Open **Log**. Pick the case or enter a custom one, choose the partner type (Firm, 2Y or 1Y), and write feedback for each section.
9. **Check your Dashboard.** Press **Update public copy** to score the feedback and refresh the read-only copy.
10. **Share it (optional).** Share the artifact link to let others see your dashboard read-only. Your casebook files, notes and "case given" marks stay private.

If the page says **"Logging is off"**, it was published without its storage. Go back to the same chat and ask Claude to republish it with the capabilities listed in the file's first comment.

## Give feedback

I'd love to hear what works and what doesn't.

1. Go to the **Issues** tab of this repository.
2. Click **New issue** and choose **Feedback**.
3. Fill in what you can. Screenshots help.

Useful things to include: what you were trying to do, what happened, which tab you were on, your browser, and any ideas for features.

## Privacy

- Your logs live in your own artifact's storage. Only you can edit them.
- Casebook PDFs, case notes and the cases you've marked as given are visible only to you.
- Sharing your link shows the dashboard only, as of your last **Update public copy**.
