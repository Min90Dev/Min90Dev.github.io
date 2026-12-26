# SeoulHop website

Marketing page, privacy policy and travel guides for the SeoulHop Android app. Plain HTML and one CSS file: no build step, no web ads, no analytics, no external scripts.

```
index.html            Landing page (English)
ko/index.html         Landing page (Korean)
privacy.html          Privacy policy (English #en, Korean #ko)
guides/*.html         Three English travel guides
404.html              Not-found page
assets/               Stylesheet, app icon, favicons
app-ads.txt           AdMob seller file (must end up at a domain root, see below)
robots.txt, sitemap.xml, .nojekyll
```

## Publish with GitHub Pages

1. Create an **empty, public** `seoulhop-web` repository on GitHub (no README, licence or `.gitignore`, so the first push is accepted; GitHub Free does not serve Pages from private repositories).
2. `git remote add origin https://github.com/<github-user>/seoulhop-web.git`, then `git push -u origin main`.
3. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, folder `/ (root)`, **Save**.
4. Wait for the green check under **Actions**, then open `https://<github-user>.github.io/seoulhop-web/`.

Placeholders are visible to visitors and search engines, so finish the January checklist before you submit the sitemap or link the site from Google Play.

## January release checklist

| # | Value | Token to replace | Where |
|---|---|---|---|
| 1 | Site base URL, no trailing slash | `https://GITHUB_USER.github.io/seoulhop-web` | canonical, Open Graph and hreflang tags and JSON-LD in every page except `404.html`; `robots.txt`; `sitemap.xml` |
| 2 | Google Play link | blocks from `<!--CTA:EN-->` or `<!--CTA:KO-->` to `<!--/CTA-->` | every page |
| 3 | Support email | `support@placeholder.invalid` | every page except `404.html` |
| 3 | Business or operator name | `[OPERATOR NAME]` | every page except `404.html` |
| 4 | AdMob publisher ID | `pub-XXXXXXXXXXXXXXXX` | `app-ads.txt` |

Also needed in `privacy.html` before release:

- `[EFFECTIVE DATE]` (appears in both languages).
- `[LOG RETENTION PERIOD]` (both languages). Decide how long server logs are kept, configure the server to match, then write it here.
- Review the statements that are your decision as operator: not directed to children under 14, emails deleted on request, and the list of data recipients. Name the hosting provider and its region if the law that applies to you requires it.

### Values 1, 3 and dates: one PowerShell command

Edit the five values, then run from the repository root. It reads and writes UTF-8 explicitly. Do not use `Get-Content`/`Set-Content` here: Windows PowerShell 5.1 would corrupt the Korean text.

```powershell
$map = [ordered]@{
  'https://GITHUB_USER.github.io/seoulhop-web' = 'https://<github-user>.github.io/seoulhop-web'
  'support@placeholder.invalid'                = '<support email>'
  '[OPERATOR NAME]'                            = '<operator name>'
  '[EFFECTIVE DATE]'                           = '<YYYY-MM-DD>'
  '[LOG RETENTION PERIOD]'                     = '<for example: 30 days / 30일>'
}
if ($map.Values -match '^<') { throw 'Fill in every value first.' }
$utf8 = New-Object System.Text.UTF8Encoding($false)
Get-ChildItem -Recurse -File -Include *.html, *.xml, robots.txt | ForEach-Object {
  $text = [IO.File]::ReadAllText($_.FullName, $utf8)
  foreach ($key in $map.Keys) { $text = $text.Replace($key, $map[$key]) }
  [IO.File]::WriteAllText($_.FullName, $text, $utf8)
}
```

The log retention period appears once in English and once in Korean, so check `privacy.html` afterwards and translate the Korean one.

### Value 2: turn "Coming soon" into a live Google Play button

Run once the store listing is public:

```powershell
$url = 'https://play.google.com/store/apps/details?id=com.seoulhop.app'
$utf8 = New-Object System.Text.UTF8Encoding($false)
$en = '<!--CTA:EN--><a class="play-btn" href="' + $url + '"><small>Get it on</small> Google Play</a><!--/CTA-->'
$ko = '<!--CTA:KO--><a class="play-btn" href="' + $url + '&amp;hl=ko"><small>다운로드</small> Google Play</a><!--/CTA-->'
Get-ChildItem -Recurse -File -Filter *.html | ForEach-Object {
  $text = [IO.File]::ReadAllText($_.FullName, $utf8)
  $text = [regex]::Replace($text, '(?s)<!--CTA:EN-->.*?<!--/CTA-->', $en)
  $text = [regex]::Replace($text, '(?s)<!--CTA:KO-->.*?<!--/CTA-->', $ko)
  [IO.File]::WriteAllText($_.FullName, $text, $utf8)
}
```

If you paste the Korean label into a `.ps1` file instead of the console, save that file as UTF-8 with BOM. The button is a plain text button; if you switch to the official Google Play badge, follow Google's badge guidelines.

## app-ads.txt must be at a domain root

AdMob looks for `app-ads.txt` at the root of the developer website listed on Google Play. A project site such as `https://<github-user>.github.io/seoulhop-web/app-ads.txt` is **not** at the root and will not be found. Choose one:

- **Custom domain** for this repository (Settings → Pages → Custom domain). The file is then served at `https://your-domain/app-ads.txt`. Use that domain as value 1.
- **User site:** also copy `app-ads.txt` into a repository named `<github-user>.github.io`, and set the Play developer website to `https://<github-user>.github.io/`.

The same applies to `robots.txt`: on a project site, search engines ignore it, so submit `sitemap.xml` in Google Search Console yourself.

## Custom domain notes

Page links are relative, so they work on any domain. `404.html` handles both the `/seoulhop-web/` path and a domain root; if you rename the repository, replace `/seoulhop-web/` in that file.

## Matching settings in the app

The app needs the same support email and the public policy URL (`<base URL>/privacy.html`) in its own `gradle.properties` (`seoulhop.supportEmail`, `seoulhop.privacyPolicyUrl`). A release build fails without them.

## Keeping the guides accurate

Fares, hours and phone numbers were checked in December 2026. Recheck before release:

- AREX fares and times: airportrailroad.com.
- Limousine bus fares and Climate Card pass prices: taken from secondary listings, confirm on official pages.
- Seoul Metro lost-property center numbers, 1330 hours and 02-120 foreign-language hours: the official pages could not be loaded at the time of writing.

Data that the app and policy depend on (ad placements, what is sent to the server, cache time) comes from app v1.0. Update `privacy.html` whenever that changes.

## Local preview

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8000/`. (`404.html` styles only load under a `/seoulhop-web/` path or at a domain root.)
