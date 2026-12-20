# Research Radar

A shared reading library for Aditya and KS: animal ethics, mind and metaethics. It has reading lists for each of you, a paper reader with a highlighter, and typed and spoken notes. Everything is shared, and each note shows who wrote it.

Live site: https://adicomingtocode.github.io/Animal-ethics-research-prep/

## How it works

- **Who you are:** the first time you open the site on a device, pick **Aditya** or **KS**. There's no sign-in. You can switch from the left menu.
- **Where data lives:** the library, reading lists, statuses, highlights and notes are stored in the Firebase Realtime Database set in `index.html`. Search for `RR_DATABASE_URL`.
- **PDFs** you drop into the reader stay on the device they were added on; they aren't uploaded. Pasted article text is shared.
- **Voice notes** use the browser's speech recognition, so they work in Chrome and Edge but not in Safari or Firefox.

## One-time setup

1. **Turn on GitHub Pages:** in the repository go to **Settings → Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and click **Save**.
2. **Set the database rules:** in the Firebase console, open **Realtime Database → Rules**, replace everything with the rules below, and click **Publish**.
3. **Import the library:** in Research Radar on claude.ai, click **Export backup** in the left menu. On the live site, click **Import backup** and choose that file. Only one of you needs to do this.

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "items":    { ".read": true, ".write": true },
    "progress": { ".read": true, ".write": true },
    "lists":    { ".read": true, ".write": true },
    "digests":  { ".read": true, ".write": true },
    "data":     { ".read": true, ".write": true }
  }
}
```

## Privacy

With no sign-in, **anyone who has the site's link or the database address can read and change the data.** The address is visible in the page source. That's the trade-off for not signing in, so don't keep anything here that you wouldn't want seen. Keep the backup file out of the repository too.

For the same reason, comment threads copied from the Facebook groups are left out when importing. To keep them, set `RR_KEEP_COMMENTS = true` in `index.html`.

If you later want only the two of you to have access, that needs Google sign-in. Ask Claude to switch it on.
