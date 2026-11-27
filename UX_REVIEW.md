# EUnicorn UX review

**Date:** 2026-10-31 · **Scope:** eunicorn.eu (home + the 4 modes) · **For:** web owner

**Method and limits.** The browser extension wasn't connected, so I didn't play the live site in a browser. This review rests on the served HTML, probes of live URLs, and a read of `web/src`. Anything marked *verify* needs a real-device check. I have not looked at dark mode, real mobile keyboards or screen-reader output.

**Overall.** The foundations are good. The core loop is clear and the hint/difficulty design is thoughtful. Reduced motion is respected, and confetti honours it too. Share text is Wordle-style and has no flag emojis, which is correct. The gaps are mostly the things that decide whether a daily game spreads and retains: link previews, a destructive tap with no confirmation, accessibility of the guess input, and mobile ergonomics.

## P0: fix before the soft launch

1. **No link previews, no manifest.** `/opengraph-image` and `/manifest.webmanifest` both return 404. The HTML has no `og:*`, `twitter:*` or `theme-color` tags. Every share to WhatsApp, LinkedIn, X or Slack renders as a bare URL, which is the main growth channel for a daily game. PLAN.md also promises a PWA.
   *Do:* add a generic OG image (brand only, no company logos, per the trademark rule in CLAUDE.md), `metadata.openGraph/twitter`, a manifest with icons, and `themeColor`.
2. **"Reveal answer" / "Show answers" is one tap, tiny, and irreversible.** It is `text-xs underline` and sits directly under the input (`WhoRaisedThisGame`, `UnicornGridGame`). A mis-tap burns the only try of the day.
   *Do:* add a confirm step, either an inline "Sure? Yes / Cancel" or a bottom sheet. Make it a clearly secondary button rather than a link-looking caption.
3. **Hint cost is hidden until you pay it.** The button says only "Hint". The core promise is "hints cost points", so show the price on the button ("Hint −1") and, ideally, what the player has spent so far. Players punished for a cost they couldn't see feel cheated.
4. **Verify the daily lock is on in production.** With `NEXT_PUBLIC_DAILY_LOCK` off, `loadProgress` returns `null` and `getTodayResult` returns `null`. A reload then restarts the game and the "once per day" rule, the streak and the countdown all stop meaning anything. This is documented as test-only, but the risk is shipping without it.
   *Do:* add a launch checklist item, and show a small "test mode" banner whenever the lock is off.
5. **The guess input is not an accessible combobox.** `CompanySearch` is a plain `<input>` plus a `<ul>` of buttons. It has no `role="combobox"`, `aria-expanded`, `aria-controls` or `aria-activedescendant`, and no `role="listbox"` or `option`. Escape doesn't close it. The list has no max-height or scroll handling. Screen-reader users can't use the main interaction of three of the four games.
   *Do:* follow the ARIA APG combobox pattern, or use a small headless library.

## P1: strong improvements

6. **Mobile keyboard vs. results.** The suggestion list opens *below* the input, which sits low on the page. On a phone the keyboard will likely cover the suggestions (*verify*).
   *Do:* open the list upward when space is tight, or `scrollIntoView({block:"center"})` on focus and use `visualViewport` to size the list. Add `enterKeyHint="go"`, `autoCapitalize="off"` and `spellCheck={false}`.
7. **Focus on the first action.** In Who Raised This the input isn't auto-focused (`autoFocus` defaults to false), so each game starts with an extra tap. The Grid does auto-focus per cell. Keep it consistent, but don't auto-focus on the intro screen, where it would pop the keyboard before the player has read anything.
8. **Touch targets under 44px.** The Hint pill is `py-1 text-sm` (~30px). The difficulty buttons are `py-2` (~36px). The reveal link is `text-xs`.
   *Do:* aim for a 44×44px minimum (WCAG 2.5.8 requires at least 24px; Apple's guideline is 44px).
9. **No visible focus styles on buttons.** There is no `focus-visible` anywhere in `src`, and the input uses `outline-none` with only a border-colour change. Keyboard users can't see where they are.
   *Do:* add a global `:focus-visible` ring in the brand colour.
10. **Nothing is announced to assistive tech.** New clues, wrong guesses, "Right/Wrong" in Higher or Lower, and the hard-mode timer have no `aria-live` region. The timer turns red at ≤3s, which is colour only. Add `aria-live="polite"` on the clue list and the verdict line. Don't announce every timer tick; announce at 5s and 3s.
11. **Difficulty is a blind choice.** The picker shows Easy / Medium / Hard with no explanation of what changes (clues at start, guess count, timer, hints). The level is locked once the game starts and decides scoring.
   *Do:* show one line under the selected level ("3 clues up front, 8 guesses, hints on"). Remembering the last level is good; keep it.
12. **Hard-mode timer fairness (Higher or Lower).** The 10s clock starts as soon as the round renders and uses `Date.now()`, so switching tabs or taking a call drains it. Reload mid-round also doesn't persist the "reviewing" state.
   *Do:* start with a short "Ready?" beat or a 3-2-1, and pause on `visibilitychange`. Show the timer as a shrinking bar, not just digits.
13. **Share button can fail silently.** `navigator.clipboard.writeText` is not in a try/catch and is unavailable on insecure contexts and some in-app browsers (Instagram, LinkedIn). That is exactly where shares originate.
   *Do:* fall back to a selectable textarea or `document.execCommand("copy")`, and show an error state.
14. **The share text is good; make the result screen a moment.** It has a verdict, a score and the "Built in Europe" card, which is a strong differentiator. Consider showing the share preview text itself on screen (players like seeing what they'll post), plus "Share" and "Copy" as separate actions.

## P2: retention and polish

15. **No stats screen.** Only a streak flame appears on the home page (and only when >0). Add a small stats view: games played, average score per mode, max streak, and a distribution. This is what Wordle-style players come back for. It is all local, so no accounts are needed.
16. **Streak protection and recovery.** One missed day wipes a streak, which is harsh for a four-mode game. Consider "streak counts if you play any mode", and say so, or offer a weekly freeze.
17. **No "How to play" after the first view.** The intro is shown once per day per mode. Add a persistent "?" in `GameHeader` that opens the rules, especially for Grid scoring (rarer answers score more).
18. **Loading and empty states.** All four games show a bare "Loading…" and then jump. Use skeletons that match the final layout to avoid layout shift. "No puzzle today. Check back tomorrow." is a dead end: link back to the other modes. Also `loadFilePuzzle` silently falls back to the fixture day (`2026-11-01`): once the schedule is live, a missing day will quietly show a stale puzzle (*verify intended*).
19. **Per-route titles.** The home page and `layout.tsx` use a static `EUnicorn` title; the play routes set `Mode · EUnicorn`. Add a description per mode and a canonical URL.
20. **Colour-blind and high-contrast.** Correct and wrong are green/red, with icons in most places. The share squares 🟩🟥 are the weak spot. Add an optional high-contrast mode (🟦🟧) as Wordle does. Also confirm contrast on the `text-muted` and `text-wrong/…` tints (*verify with a contrast checker*).
21. **Dark mode.** There are no dark-mode styles. Most players play in the evening or in bed. Worth doing once the palette settles. Logo tiles are already white, so they will survive it.
22. **Feedback micro-moments.** The shake and flip-in animations are nice. Add subtle haptics (`navigator.vibrate`) on wrong answers on Android, and make sure the newly revealed clue is scrolled into view after a wrong guess.
23. **Perceived performance.** The home page preloads 9 logo images, and the dataset is only ~25 KB today. That is fine now, but plan for it growing to 300–500 companies: gzip, cache headers, or split by mode, and consider a service worker (the PWA from the plan) for offline play.
24. **Trust and content details.** The "Funding data: Tech.eu (CC BY 4.0)" credit appears only on Who Raised This. Make the attribution consistent wherever that data is shown. Add a "Report a mistake" link per puzzle, which is useful since facts are `verified: false` in seed data.

## Suggested order

1. OG image, manifest, theme colour (P0-1).
2. Confirm dialog on "reveal" (P0-2) and hint price on the button (P0-3).
3. Daily lock checklist (P0-4).
4. Combobox, focus rings, live regions, touch targets in one accessibility pass (P0-5, P1-8, 9, 10).
5. Mobile keyboard and share fallback, tested on real iOS and Android (P1-6, 13).
6. Stats screen and how-to-play (P2-15, 17).

*Everything above is feedback only. No code was changed.*
