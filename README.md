# Research Radar

A shared reading library for animal ethics, mind and metaethics. It has reading lists for Aditya and KS, a paper reader with a highlighter, and typed and spoken notes.

Everything is in one file, `index.html`. There's nothing to build or install.

## Put it on GitHub Pages

1. Create a new repository, for example `research-radar`. Make it **private** if you can; see "Privacy" below.
2. Upload `index.html`, `.nojekyll`, `firestore.rules` and this README.
3. In the repository, go to **Settings → Pages**, choose **Deploy from a branch**, pick `main` and the `/ (root)` folder, then press Save.
4. After a minute the site is at `https://<your-username>.github.io/research-radar/`.

## Bring your library over

1. In Research Radar on claude.ai, click **Export backup** at the bottom of the left menu. This saves a `.json` file.
2. On your GitHub site, click **Import backup** in the left menu and choose that file.

The backup contains the library, the reading lists, reading statuses, and your own highlights and notes.

**Don't commit the backup file to the repository.** It contains your private notes.

## Two ways to store data

**Without Firebase (the default).** Everything stays in the browser you're using. It's quick to try, but Aditya and KS won't see each other's changes. Use Export backup to keep a copy.

**With Firebase (shared between Aditya and KS).**

1. Go to https://console.firebase.google.com and create a project. The free Spark plan is enough.
2. Go to **Build → Firestore Database → Create database**, using production mode.
3. Go to **Build → Authentication → Get started**, then **Sign-in method**, and enable **Google**.
4. In **Authentication → Settings → Authorized domains**, add `<your-username>.github.io`.
5. Go to **Project settings → Your apps → Add app → Web**. Copy the `apiKey`, `authDomain`, `projectId` and `appId` values into the `RR_FIREBASE_CONFIG` block in `index.html`. Search the file for `RR_FIREBASE_CONFIG` to find it.
6. Open `firestore.rules` and put Aditya's and KS's Google email addresses in place of the example ones. Paste the whole file into **Firestore → Rules** and press Publish.
7. Open the site, sign in with Google, and use **Import backup** once to load the library.

The Firebase web settings aren't secret; Google designs them to sit in web pages. What keeps the data private is the rules file, which only lets those two email addresses in. Each person's highlights and notes can only be read by that person.

## Privacy

- A GitHub Pages site is public even when the repository is private, unless you're on a paid GitHub plan.
- `index.html` itself contains no library data, so the public page is empty until someone signs in or imports a backup.
- Some items in the library came from Facebook groups, including comment threads. Keep them out of anything public.

## Good to know

- **Voice notes** work in Chrome and Edge, using the browser's own speech recognition. Safari and Firefox don't support it.
- **Reading a paper from a link.** No web page can load another site's text, so this version works like the claude.ai one: Read & annotate opens the paper in a new tab, and you copy and paste it in or drop in the PDF. The next step is a browser extension that brings the same tools onto the paper's own page.
- **Removing a highlight.** Double-click it. If it had a note attached, the note is kept. Undo is offered for a few seconds.
