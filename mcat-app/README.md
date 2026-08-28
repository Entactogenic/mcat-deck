# MCAT Deck — installable web app

110 flashcards with Leitner-style spaced repetition. Once installed it works offline,
opens full-screen from your home screen, and keeps your progress on the device.

## Files

```
index.html              the whole app (cards, styling, logic — one file)
manifest.webmanifest    name, icon and standalone-launch settings
sw.js                   service worker; makes it work with no signal
icons/                  app icons, including the 180px one iOS uses
```

## Step 1 — put it online (about 10 minutes, once)

You need an HTTPS address. Offline mode and home-screen install both refuse to
work from a plain file on disk, which is why this step exists.

### GitHub Pages (free, permanent)

1. Sign in at [github.com](https://github.com) (create an account if you don't have one).
2. Click **+** (top right) → **New repository**. Name it `mcat-deck`.
   Set it to **Public** — Pages requires that on free accounts. Create it.
3. On the empty repo page, click **uploading an existing file**.
4. Drag in `index.html`, `manifest.webmanifest`, `sw.js`, **and the whole `icons` folder**.
   Wait for all of them to appear in the list, then **Commit changes**.
5. Go to **Settings** → **Pages** (left sidebar).
   Under *Build and deployment*, set Source to **Deploy from a branch**,
   branch **main**, folder **/ (root)**. Save.
6. Wait 1–2 minutes, then reload that Settings → Pages screen. It will show:
   `https://<your-username>.github.io/mcat-deck/`

That URL is the app.

### Netlify Drop (faster, less permanent)

Go to [app.netlify.com/drop](https://app.netlify.com/drop) and drag the whole
`mcat-app` folder onto the page. You get a URL in about 20 seconds. Sign in to
keep the site permanently, otherwise it expires.

## Step 2 — install it on your iPhone

1. Open the URL **in Safari** — not Chrome, not the in-app browser in Messages.
   Only Safari can add to the home screen on iOS.
2. Tap the **Share** button (square with an arrow, at the bottom).
3. Scroll down and tap **Add to Home Screen**.
4. Name it whatever you want, tap **Add**.

You'll get an icon on your home screen. Opening it launches the app full-screen
with no Safari chrome, and after that first open it works with no signal —
on the subway, in a basement, on a plane.

## Using it

- **Tap the card** or **Reveal** to flip it.
- **Got it** pushes the card further out: 1 day → 3 → 7 → 16 → 35 → 75.
  The button tells you when you'll see it next.
- **Again** resets it to box 0 and brings it back at the end of the session.
- **Swipe right** = Got it, **swipe left** = Again, once the card is flipped.
- The **filter icon** picks a section or resets progress.
- The **list icon** switches to browsing all 110 cards straight down.

The "due" badge at the top is how many cards are ready right now. When it hits
zero you're done for the day — that's the point of the scheduling, and cramming
past it is worth less than coming back tomorrow.

## Arena

The crossed-swords icon in the top bar. Five enemy casters per match; each one is
casting a card, and you interrupt by **typing the answer** — no multiple choice.

Every card carries 2–4 required concepts with synonym lists. Your typed answer is
normalized (superscripts, Greek letters, spacing all flattened) and scored against
them. Damage scales with the fraction of concepts you land: all of them is a clean
interrupt for 20, half is a partial, none and the cast goes off and hits you. Damage
taken ramps 12% per caster — that's the dampening.

Cooldowns, one match each unless noted:

- **Power Word: Shield** — absorbs the next hit entirely.
- **Penance** (×2) — reveals one concept you haven't written yet. Caps that card at 75%.
- **Fade** — skip the caster, no damage either way.

Rating starts at 1500 and moves ±10–40 on the result, weighted by concept accuracy.
Tiers follow the real ladder: Combatant 1000/1200, Challenger 1400/1600, Rival
1800/1950, Duelist 2100, Elite 2300, and the Gladiator counter starts at 2300.

**The grader is a keyword matcher, not a reader.** It will occasionally mark a right
answer wrong when you phrase something it doesn't have a synonym for. That's what the
**"I actually had this"** button is for — it awards full credit and fixes the damage
retroactively. If a card misjudges you twice, flag it and I'll widen its synonyms.

Missed cards drop back to box 0 and return in your normal review the same day, so the
arena and the flashcards share one schedule rather than competing.

## Two things worth knowing

**Progress lives on the device.** It's stored in the browser, not in an account.
Studying on your laptop and your phone gives you two separate piles of progress,
and deleting the app clears it. If that becomes a problem, Anki is the answer —
it syncs across devices and has a much better scheduler than this.

**Install it rather than bookmarking it.** iOS clears website data for sites you
haven't visited in a while, but home-screen web apps are exempt from that.
An installed app keeps your progress; an open Safari tab may not.

## Changing the cards

They're a JSON array near the bottom of `index.html`, starting at `var CARDS =`.
Each entry is `{"s": section, "t": topic, "f": front, "b": back}`. Add or edit
freely, then re-upload `index.html`.

If you change anything, also bump `var CACHE = "mcat-deck-v1"` in `sw.js` to
`v2`, `v3`, and so on. Without that, phones that already installed the app will
keep serving the old cached copy.

Progress is keyed to the *front text* of each card, so reordering the deck or
adding cards won't lose your history — only rewording a front will reset that
one card.
