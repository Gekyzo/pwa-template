# Changelog

Technical changes, newest first. What a user sees of a version goes to `release-notes/`, in each language of the app.

## Unreleased

- Blank screen after an update for a signed-in user (SW-4, SW-6): `respond` of `sw.js` matched with `ignoreSearch`, and the oldest entry won, the page stored under the sign-in return `./?code=…&state=…`, which `refresh` never replaced. A deploy that changes the import map then left that old page with modules it cannot resolve. New `cacheKey(url)` drops the query for each `put` and `match`; the cache is `pwa-template-shell-v6`, so activation deletes the v5 entries.

## 0.1.4 - 2026-10-31

- The What's new sheet shows `**…**` in bold (VER-22): `textParts` of `src/onboarding.js` gives a part between two `**` outside a key `strong: true`, keys inside it too, and the note renderer of `src/ui/whatsnew.js` wraps it in a `<strong>`. A `**` with no pair stays as text.
- **Delete all data** in Settings › Backup, as in pwa-shopping-list (SET-2): `resetAll` in `src/storage.js` removes each `localStorage` key of the app, `<slug>.*`, and no key of another app of the origin; the page loads again as a new install. With a session the question says that it also logs out (`signedIn` of `src/ui/account.js`). Keys `settings.reset`, `reset.confirm`, `reset.confirmLocal`, `error.resetFailed`.

## 0.1.3 - 2026-10-25

- Google sign-in and the approval gate of the PocketBase server, with an offline choice, as in `pwa-wardrobe` (ACC-1 to ACC-10, `docs/spec/08-account.md`): `src/pocketbase.js`, `src/session.js`, `src/ui/account.js`. The app opens for an approved Google account or, after **Use offline**, with no account. Nothing syncs. Keys `pwa-template.session`, `pwa-template.offline` and `pwa-template.oauth` (`sessionStorage`). The shell cache is `pwa-template-shell-v5`.

## 0.1.2 - 2026-10-24

- Release notes: `release-notes/<lang>.md`, one file per catalog, released with the version by `npm run release`, which stops when the languages disagree. The app shows the unseen versions in a What's new sheet after an update (`nextSeen`, seen version in storage) and every version from Settings › Help. This file is now the technical record.

## 0.1.1 - 2026-10-24

- The message that shows after an action, with its undo, is a raised card in the colours of the screen. It is no longer a black box in light and a white box in dark.
- The icon of Settings is a gear, as in the other apps of the family.
- The new look of the family of apps: the Geist font, a stone ground, square corners and green
  for the main action. From 600px the rail stands at the side of the hand.
- The note sheet has a head with **Close** and keeps **Save** at the bottom. A drag down of its
  head closes it. An empty list of notes offers **Add note**.
- Settings groups its choices into rows: **Backup**, **Preferences** (language, hand and theme,
  each with its current value), **Modules**, **App** and **Help**. **App** shows only when the
  install is offered.
