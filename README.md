# UnChalked

Turn your class materials into flashcards, quizzes and short readings, with an AI chat doing the writing. UnChalked runs in your browser and works offline. It syncs your progress across your devices and installs on your phone like an app.

**Try the demo:** https://unchalked.github.io/unchalked/

---

## Fastest start: let your AI walk you through it

**Easiest:** open the setup page: https://unchalked.github.io/unchalked/setup — it walks you through with buttons. You can start with no account.

Or paste this into any AI chat (ChatGPT, Claude, Gemini…):

> Set me up with UnChalked: https://unchalked.github.io/unchalked/start.txt

It works better than the GitHub link because many AI chats can't read GitHub pages. If your AI can't open links, paste this whole page into the chat instead.

Plan on about 10 minutes and a free GitHub account. Without a GitHub account you can still use the [offline version](#offline-version-no-github-account).

---

## Setup by hand (about 10 minutes)

1. **GitHub account.** Sign in at [github.com](https://github.com), or create a free account.
2. **Make your copy.** On this page, click the green **Use this template** button, then **Create a new repository**. Pick a name such as `unchalked`, keep it **Public**, and click **Create repository**.
3. **Turn on your website.** In your new repository, open **Settings → Pages**. Under *Build and deployment*, set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**. About a minute later your site is live at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
4. **Open your site** and follow its **Get started** checklist:
   - **Connect your GitHub token.** Tap **Set up**. GitHub's token form opens with everything filled in. Under **Repository access**, choose **Only select repositories** and pick your repository. Then **Generate token**, copy it, and paste it into UnChalked. GitHub shows the token only once, so save it in a password manager before leaving the page. This one token turns on sync across devices and lets you add decks from your site.
   - **Make your first deck.** Tap **Copy AI deck prompt** and paste it into any AI chat together with your class materials (study guide, slides, notes, textbook chapter). The AI asks a few quick setup questions, then gives you the deck as a block of JSON. Tap **Add a deck**, paste it in, and tap **Publish**. It appears about a minute later.
   - **On your phone:** in Safari tap **Share → Add to Home Screen** (Android: Chrome menu **⋮ → Add to Home screen**). Open UnChalked from the home screen and paste your token there once too, because the home-screen app keeps its own storage.
5. **Optional:** remove the demo deck with **⋯ → Remove from site** on its card.

## What you can do from your site

- **Add a deck:** paste the AI's JSON, add a friend's deck from a link, or upload a saved `.html` file. Paste the prompt's *add* or *upgrade* results to merge them into an existing deck.
- **Share with friends:** every deck has a **Share with friends** button. It asks whether your friend already uses UnChalked. If they do, they add the deck with **Add a deck → From a link** and get their own copy, with their own progress; when you improve the deck, their card shows **Update available**. If they don't, they get a link that opens the deck right away with no account, and they can set up their own UnChalked from there.
- **Share UnChalked:** tap **💬 Share UnChalked with a friend** at the bottom of the launcher, or use **Settings → Share UnChalked** in any deck.
- **Updates:** when a new version of UnChalked comes out, your site shows **UnChalked update available**. One tap updates the app in all your decks. Your decks and your progress don't change.
- **Study buddies:** tap **Buddies**, turn on sharing and send your code to a friend. When you've both added each other's code, your decks show each other's **% mastered** and **day streak 🔥**.
- **Folders:** tap the **✎ pencil** to organize. Drop one deck on another to make a folder, drop a folder on a folder's name to nest it (up to 3 levels), drag ⠿ to reorder, or tap **Group by class**. You can remove decks there too. Sort by **Recent** (last opened, then newest added) or **My order**. Your 3 most recently opened decks also sit at the top. With sync on, your folders follow you to your other devices.
- **Edit a deck:** open it, change it in **Edit**, then tap **Save to my site**. Your changes show on all your devices, and friends who added the deck see **Update available**. **Save as HTML** (under **▾**) downloads a file instead.
- **Set up your phone:** tap **Token → Set up my phone** on your computer and scan the QR code with your phone's camera. Only do this when nobody else can see your screen. On iPhone, the Home Screen app keeps its own storage, so paste the token there once (your site shows a **Copy token** button).
- **Pin decks:** tap **📌 Pin** on a deck to keep it at the very top (up to 6). Pins sync to your other devices.
- **Make a deck with AI:** **Add a deck → Make a new deck with AI** opens Claude or ChatGPT with the instructions ready. Upload your class files there, copy the AI's whole reply, come back and tap **Paste deck**.
- **Optional Claude skill:** use Claude a lot? Install [the UnChalked skill](https://unchalked.github.io/unchalked/unchalked-deck-skill.zip) (Customize → Skills → Upload a skill, with Code execution on). Then say "make an UnChalked deck" and Claude hands you a ready deck file.
- **Study your way:** Learn goes in rounds of 10 and remembers where you left off on each device; in a deck's **Settings** you can count progress from questions only and set how many right answers count as mastered.
- **Practice tests:** pick one practice test from your deck (taken in its written order, short answers last) or a random mix, choose how long, then take a timed test with no feedback until the end. Multiple-choice is scored right away; **Grade with AI** copies your short answers with the grading guide so Claude or ChatGPT can grade them.
- **Safer shuffling:** answers that refer to each other ("Both A and B") keep their order automatically, and deck makers can mark any question `"shuffle": false`.
- **Rename or remove decks** with the **⋯** button on each card.
- **Send feedback** with the link at the bottom of your site, or in any deck's **Settings**.

## Good to know

- **Your site is public.** Free GitHub Pages sites can be opened by anyone who has the link. Decks built from an instructor's materials might not be meant for public sharing, so check your course's rules before posting them.
- **Your progress** syncs through a "secret" Gist in your GitHub account. Secret Gists are unlisted, not locked: they don't show up in search, but anyone given the exact link could open one. It holds only study stats (which items you got right or wrong, and when).
- **Mistakes can be undone.** Every add, update, rename or removal is saved in your repository's history on GitHub (the **Commits** list), so an earlier version of a deck can always be recovered.
- **Your token is like a password.** Paste it only into UnChalked. It stays in your browser and is sent only to GitHub. If it ever leaks, delete it on GitHub (**Settings → Developer settings → Personal access tokens**) and make a new one.
- **When the token expires** (after a year), make a new one and paste it in again. No progress is lost: it keeps saving in each browser and catches up when you reconnect. Enter the expiry date when you connect and UnChalked reminds you two weeks before.
- **Buddy cards** (only if you turn sharing on) are another secret Gist holding the name you pick and, per deck, % mastered, day streak and when you last studied. Anyone with your code can see it, so send it only to friends. Turning sharing off empties it.
- **Progress** saves in each browser even without sync. Sync just keeps your devices in step.

## Offline version (no GitHub account)

The easiest way is the [setup page](https://unchalked.github.io/unchalked/setup?path=local): paste your deck, then keep it in that browser or download it as a file. It explains the pros and cons of each. To do it by hand:

1. Download the app: open [the demo](https://unchalked.github.io/unchalked/demo.html) and save the page (**File → Save Page As…**, or on a phone **Share → Save to Files**). You can also download `demo.html` from this repository with the **Download raw file** button.
2. Open the saved file in your browser.
3. Get deck JSON from any AI chat with [DECK_PROMPT.md](DECK_PROMPT.md) and your class materials.
4. In the app go to **Edit → Import / export**, paste the JSON, choose **Replace**, and apply it. Then **Edit → Deck & file → Save as HTML** gives you your own deck file.

Progress then stays in that one browser.

---

## For AI assistants helping someone set this up

If they can click links, send them to the setup page, https://unchalked.github.io/unchalked/setup, which walks them through with buttons. The full AI guide is at https://unchalked.github.io/unchalked/start.txt.

Otherwise, you are guiding a student through setting up UnChalked. They do every click themselves, and you explain one step at a time, waiting for them to confirm each one. **Never ask for, accept or handle their GitHub token or password.** If they paste a token into the chat, tell them to delete it on GitHub and make a new one.

1. Ask whether they have a GitHub account. If not: github.com/signup (free).
2. Have them open https://github.com/unchalked/unchalked, click **Use this template → Create a new repository**, name it (e.g. `unchalked`), keep it **Public**, and click **Create repository**.
3. Have them open **Settings → Pages** in their new repository and set **Source: Deploy from a branch**, **Branch: main**, **/ (root)**, then **Save**. Their site will be at `https://THEIR-USERNAME.github.io/REPOSITORY-NAME/` after about a minute (refresh until it loads).
4. On their site, the **Get started** checklist leads the way. For **Set up**: the token form is pre-filled, and they only need to choose **Only select repositories →** their repository, then **Generate token**. GitHub shows the token only once, so tell them to save it right away in a password manager (not notes, email or chat). They paste it into UnChalked, not into the chat.
5. **First deck:** read the deck prompt at https://unchalked.github.io/unchalked/DECK_PROMPT.md and follow it exactly. Ask its setup questions, ask the student for their class materials, then reply with the deck JSON block and the notes it specifies. Tell them to tap **Add a deck** on their site, paste the JSON, and tap **Publish**. If you can't open that link, ask them to tap **Copy AI deck prompt** on their site and paste it to you.
6. **Phone:** Safari **Share → Add to Home Screen** (Android: Chrome **⋮ → Add to Home screen**), then paste the token once inside the home-screen app.
7. If they only want a one-time offline file with no GitHub account, use the *Offline version* steps above instead.

---

Questions or ideas: use **Send feedback** in UnChalked.

Current version: launcher 2.0 · app 5.8
