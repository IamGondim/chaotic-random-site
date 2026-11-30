# Chaotic Random: website

The public site of Chaotic Random, the studio (and its first game), hosted on GitHub Pages at chaoticrandom.com:

- `index.html`: the studio home, listing the games
- `chaotic-random/`: the Chaotic Random game's page (add one folder per new game)
- `boti/`: Bot.i, the coding game for kids: its page, its own privacy policy (`boti/privacy.html`, English and
  Portuguese; Bot.i collects no personal data, so it doesn't share the Chaotic Random policy), icon and link preview image
- `privacy.html`: the Chaotic Random game's privacy policy (English and Portuguese), linked from AdMob, Google Play, the App Store
  and the app's Settings. Keep it in step with what the app collects (see the game's `docs/BACKEND.md`).
- `app-ads.txt`: tells ad buyers which AdMob account may sell ads in the app. It must be at the root of the
  developer website listed in both stores, and covers every game in the same AdMob account.
- `robots.txt` and `sitemap.xml`: help search engines find the pages (the sitemap lists every public page; add new
  pages to it). `/boti/updates/` (the app's live update files) is kept out of search.
- `google-play-badge.png`: Google's official "Get it on Google Play" badge, used by the game pages.

Each page has a canonical link, and the home page and Bot.i page carry schema.org data (`application/ld+json`)
describing the studio, the app and its trailer, so search results can show them properly. The Bot.i trailer
loads from YouTube only when someone presses play (until then it's a local thumbnail, with no YouTube requests).
