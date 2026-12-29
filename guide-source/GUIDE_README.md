# Avatour User Guide — README

This document covers everything you need to know to edit, build, and publish the Avatour User & Best Practices Guide.

---

## Repository structure

```
test-repository/
  dist/
    avatour-guide.html              ← Standalone HTML — English (share with customers)
    avatour-guide-embed.html        ← Embedded on avatour.com/user-guide via iframe
    avatour-guide-print.html        ← Open in Chrome → Save as PDF — English
    avatour-guide-it.html           ← Standalone HTML — Italian
    avatour-guide-embed-it.html     ← Embedded on avatour.com/user-guide-it via iframe
    avatour-guide-print-it.html     ← PDF-ready — Italian
    avatour-guide-es.html           ← Standalone HTML — Spanish
    avatour-guide-embed-es.html     ← Embedded on avatour.com/user-guide-es via iframe
    avatour-guide-print-es.html     ← PDF-ready — Spanish
    avatour-guide-fr.html           ← Standalone HTML — French
    avatour-guide-embed-fr.html     ← Embedded on avatour.com/user-guide-fr via iframe
    avatour-guide-print-fr.html     ← PDF-ready — French
    avatour-guide-de.html           ← Standalone HTML — German
    avatour-guide-embed-de.html     ← Embedded on avatour.com/user-guide-de via iframe
    avatour-guide-print-de.html     ← PDF-ready — German
    avatour-guide-pt.html           ← Standalone HTML — Portuguese (Brazil)
    avatour-guide-embed-pt.html     ← Embedded on avatour.com/user-guide-pt via iframe
    avatour-guide-print-pt.html     ← PDF-ready — Portuguese (Brazil)
    avatour-guide-th.html           ← Standalone HTML — Thai
    avatour-guide-embed-th.html     ← Embedded on avatour.com/user-guide-th via iframe
    avatour-guide-print-th.html     ← PDF-ready — Thai
    avatour-guide-vi.html           ← Standalone HTML — Vietnamese
    avatour-guide-embed-vi.html     ← Embedded on avatour.com/user-guide-vi via iframe
    avatour-guide-print-vi.html     ← PDF-ready — Vietnamese
    avatour-guide-zh.html           ← Standalone HTML — Chinese (Simplified)
    avatour-guide-embed-zh.html     ← Embedded on avatour.com/user-guide-zh via iframe
    avatour-guide-print-zh.html     ← PDF-ready — Chinese (Simplified)
    avatour-guide-ko.html           ← Standalone HTML — Korean
    avatour-guide-embed-ko.html     ← Embedded on avatour.com/user-guide-ko via iframe
    avatour-guide-print-ko.html     ← PDF-ready — Korean
  guide-source/
    Avatour User and Best Practices Guide.md          ← English source — edit this
    Avatour User and Best Practices Guide - IT.md     ← Italian — auto-generated, do not edit
    Avatour User and Best Practices Guide - ES.md     ← Spanish — auto-generated, do not edit
    Avatour User and Best Practices Guide - FR.md     ← French — auto-generated, do not edit
    Avatour User and Best Practices Guide - DE.md     ← German — auto-generated, do not edit
    Avatour User and Best Practices Guide - PT.md     ← Portuguese (Brazil) — auto-generated, do not edit
    Avatour User and Best Practices Guide - TH.md     ← Thai — auto-generated, do not edit
    Avatour User and Best Practices Guide - VI.md     ← Vietnamese — auto-generated, do not edit
    Avatour User and Best Practices Guide - ZH.md     ← Chinese (Simplified) — auto-generated, do not edit
    Avatour User and Best Practices Guide - KO.md     ← Korean — auto-generated, do not edit
    Avatour User and Best Practices Guide - EN-prev.md ← Auto-generated snapshot for change detection — do not edit
    GUIDE_README.md                 ← This document
    build.py                        ← Build script — do not edit unless needed
    deepl-glossary.csv              ← Terms DeepL must keep or translate in a fixed way (the brand name Avatour and the two app names) — this one you may edit
    deepl_glossary_check.py         ← Live check of the glossary against DeepL (started from GitHub Actions)
    tests/
      test_deepl_glossary.py        ← Automated tests for the glossary and the brand-name check
      mock_deepl.py                 ← Simulated DeepL used by the tests
  .github/
    workflows/
      build-guide.yml               ← GitHub Actions workflow — do not edit
      test-deepl-glossary.yml       ← Manual test: Actions → Test DeepL glossary → Run workflow
```

> **Note:** Never edit files in `dist/` manually. They are rebuilt automatically on every push. All translated Markdown files (IT, ES, FR, DE, PT, TH, VI, ZH, KO) and `EN-prev.md` are also auto-generated — **only ever edit the English source file**. GitHub Desktop may show `dist/` files as changed after a build — just ignore this.

---

## The tools

| Tool | Purpose |
|------|---------|
| **MacDown** (Mac app) | Writing and editing the English guide source file |
| **GitHub Desktop** (Mac app) | Committing and pushing changes to GitHub |
| **GitHub** (github.com) | Stores the files, runs the automated build |
| **GitHub Actions** | Auto-translates changed sections and builds all thirty HTML outputs on every push |
| **GitHub Pages** | Hosts the embed files so Webflow can load them via iframe |
| **Cloudinary** | Hosts all screenshots used in the guide |
| **DeepL API** | Powers automatic IT, ES and FR translation — free tier (500,000 chars/month) |

---

## The editing workflow (every time)

1. **Edit** the English Markdown source file in MacDown and save
2. **Open GitHub Desktop** — your changes appear highlighted in green/red
3. **Type a short summary** in the Summary field (e.g. `Update onsite operator section`)
4. **Click Commit to main**
5. **Click Push origin**
6. **Go to github.com → your test-repository → Actions tab** — a build starts automatically within seconds
7. You will see two types of runs in the list:
   - **Build Avatour Guide** — this is your build (the one that matters)
   - **pages build and deployment** — GitHub's own deployment process (ignore this one)
8. Click the most recent **Build Avatour Guide** run — wait for the green checkmark
9. Scroll to the bottom of the run page → **Artifacts** → click the zip file to download
10. Unzip → you have all fifteen updated HTML files

**The Webflow pages update automatically** — no action needed in Webflow after the build completes.

Total time from saving in MacDown to the website updating: about 1–3 minutes (translation with DeepL is very fast).

---

## How auto-translation works

Every time you push a change to the English source file, the build script automatically:

1. Compares the current English file against `EN-prev.md` (a snapshot of the last build)
2. Identifies which `##` sections have changed
3. Sends only the changed sections to the **DeepL API** for translation into Italian, Spanish, French, German, Portuguese, Thai, Vietnamese, Chinese (Simplified) and Korean
4. Updates the translated Markdown files (IT, ES, FR, DE, PT, TH, VI, ZH, KO) with the new translations
5. Rebuilds all thirty HTML outputs (ten languages × three formats) from the updated source files
6. Saves the current English file as the new `EN-prev.md` for next time

**You never need to manually translate anything.** Just edit the English file and push.

**Cost:** The Avatour account is on **DeepL API Pro** — no volume restrictions, pay-as-you-go at €22 per 1,000,000 characters (price as shown in the DeepL account at the time of writing — verify on deepl.com). DeepL bills the source characters sent for each target language. The English guide is roughly 50,000 characters, so a full re-translation of all nine target languages is very approximately 450,000 characters (about €10). Normal edits only send the changed sections and cost a fraction of that.

**What a change costs.** The unit of translation is the whole `##` section: a change anywhere inside a `##` section re-translates that complete section in all nine languages, even if you only changed one word or only the formatting (for example removing blank lines between bullets). In the guide as of September 2026 the seven `##` sections range from about 700 to 14,400 characters, which is roughly €0.15 to €2.85 per section for all nine languages at €22 per million characters (check the current section sizes and price before relying on these figures). So:
- Do all edits to one `##` section together and commit once. A formatting tidy-up in a second commit translates the same section again.
- Several commits on the same day that touch the same section pay for that section each time.
- A hand correction in a translated Markdown file is overwritten as soon as the English text of that section changes and the section is translated again.

**If translation is skipped:** The build log will show `[TRANSLATE] 0 section(s) changed` — this is normal if your push only changed `build.py` or other non-content files. The HTML is still rebuilt correctly.

**DeepL API key:** Stored as a GitHub Actions secret named `DEEPL_API_KEY`. Managed at deepl.com under the Avatour company account.

---

## Brand name and terminology (DeepL glossary)

**The problem it solves.** Headings are sent to DeepL as short separate texts. Without context DeepL sometimes writes the brand name in the target script, for example "아바투어" instead of "Avatour" in Korean (found on 15 November 2026 in 7 places of the Korean guide, in headings, body text and an image caption). It was inconsistent: the same name stayed "Avatour" in most places.

**Terms in the glossary now** (all ten language columns hold the same text as the English term, i.e. "keep exactly as is"):

| English term | Where it is used |
|---|---|
| `Avatour` | Brand name, everywhere |
| `Avatour Camera Control App` | The iOS/Android phone app (section 5.4 and other sections) |
| `Avatour 360° Camera App` | The app on the Pano X V2 camera |

Added on 29 December 2026: the two app names. A different spelling in the English guide (for example "Avatour Camera App" or "Camera Control App" without "Avatour") is **not** in the glossary and **not** covered by the brand-name check, which counts the exact written form. If you rename an app in the English guide, add or change the row in the CSV as well.

**How it works now**
- The terms live in `guide-source/deepl-glossary.csv`. The first column is `en`, then one column per language code (`it, es, fr, de, pt, vi, zh, ko, th`). A cell holds the agreed translation. **The same word as in English means "keep as is"** (that is how `Avatour` and the two app names are set up). An empty cell means no rule for that language.
- Whenever the build translates something, it makes sure DeepL has an up-to-date glossary for each language (named `avatour-guide-xx-<fingerprint>`) and uses it for the translation. If the CSV changes, a new glossary is created automatically and the outdated one is removed. Only glossaries with this name pattern are ever touched.
- **Thai** is the exception: DeepL does not offer glossaries for Thai (DeepL API documentation: glossaries work "with the exception of Thai"; checked again on 29 December 2026), so Thai is translated without one. The Thai column in the CSV is therefore not sent to DeepL. It is still used by the brand-name check below, which covers Thai for all three terms. If the check reports a translated app name in the Thai file, correct it by hand in `TH.md` (as was done for Korean).
- The build never fails because of the glossary. If DeepL rejects a glossary or the API has a problem, the text is translated without it and a yellow warning appears on the Actions run. DeepL calls are also retried automatically on temporary errors.

**Adding or changing a term**
1. Edit `deepl-glossary.csv` (plain text, UTF-8; a text editor is safest). One row per English term, no term twice, no tabs or line breaks inside a cell, at most 1024 bytes per cell. Example row: `Avatour Camera Control App,Avatour Camera Control App,...` (the term, then one cell per language column — ten cells with the same text for a term that must stay in English). A term that contains a comma needs quotes around the cell.
2. Commit and push. The glossary is updated at the next translation.
3. **It only affects text translated from now on.** Existing translations stay as they are. To apply a new or changed term to existing text in a language, that language has to be translated again, with the same two-push procedure as when adding a language (only that language active, `EN-prev.md` deleted in the same commit as the `build.py` change).
4. Run **Actions → Test DeepL glossary → Run workflow** and check the result (see below).

**Brand-name check (automatic).** At every build, the log shows "Step 1b: Brand-name check". For each language and each protected term (term with the same translation as English: `Avatour` and the two app names) it compares, section by section, how often the term appears in English and in the translation. Each term is counted separately, so a translated app name is reported even when the word "Avatour" itself survived (for example German "Avatour-Kamera-Steuerungs-App"). A **yellow warning on the Actions run** means a translation has fewer occurrences than English, so something was transliterated or dropped. Warnings never fail the build. To fix one, correct the translated Markdown file by hand (it is reused as long as the English text of that section does not change) or translate that language again.

**Tests**
- 48 automated tests (`guide-source/tests/`) check the glossary logic against a simulated DeepL, so they cost nothing. Since 29 December 2026 they also read the real `deepl-glossary.csv` and fail if a language column or one of the three protected terms is missing, and they check that a translated app name is reported by the brand-name check.
- **Actions → Test DeepL glossary → Run workflow** runs these tests and then a live check against the real DeepL API (a few cents at most; it creates the real glossaries and changes nothing in the repository). Run it after every change to the translation code or the glossary. A green run means both passed; the run summary shows a table per language with how many of the three protected terms were kept (for example `3/3`). Since 29 December 2026 the live test sentences contain both app names.
- First live run (15 November 2026): green; the glossary was accepted for IT, ES, FR, DE, PT, VI, ZH and KO (PT-BR and ZH-HANS work with the `pt` and `zh` glossaries), Thai reported as "no glossary possible", and the brand-name check found no problems in the existing language files (the Korean file had been corrected by hand that day).
- **What the live test does not prove** (also true for the app names): the short test sentences did not trigger the original Korean problem (DeepL kept "Avatour" in them even without a glossary), so the protective effect of the glossary rests on how DeepL glossaries work and on the brand-name check as a safety net, not on a live demonstration.

**First use on real text (November 2026).** After English edits in sections 1 and 6, the build translated both sections into all nine languages with the glossaries. The run was reported as successful and the Korean page showed "Avatour" in Latin letters in the title, the headings, the sidebar and the body text. The hand corrections that had been made in `KO.md` inside those two sections were replaced by the new translation, as expected (see "What a change costs").

**Not covered yet:** agreeing one translation per language for role terms such as Host (Chinese currently uses both 主机 and 主持人 and Vietnamese both "chủ trì" and "Chủ nhà" for the same role — to be confirmed by a native speaker). Once decided, they go into the CSV as new rows.

---

## Multi-language setup

| Language | Source file | Webflow page |
|----------|------------|--------------|
| English | `Avatour User and Best Practices Guide.md` | `avatour.com/user-guide` |
| Italian | `Avatour User and Best Practices Guide - IT.md` | `avatour.com/user-guide-it` |
| Spanish | `Avatour User and Best Practices Guide - ES.md` | `avatour.com/user-guide-es` |
| French | `Avatour User and Best Practices Guide - FR.md` | `avatour.com/user-guide-fr` |
| German | `Avatour User and Best Practices Guide - DE.md` | `avatour.com/user-guide-de` |
| Portuguese (Brazil) | `Avatour User and Best Practices Guide - PT.md` | `avatour.com/user-guide-pt` |
| Thai | `Avatour User and Best Practices Guide - TH.md` | `avatour.com/user-guide-th` |
| Vietnamese | `Avatour User and Best Practices Guide - VI.md` | `avatour.com/user-guide-vi` |
| Chinese (Simplified) | `Avatour User and Best Practices Guide - ZH.md` | `avatour.com/user-guide-zh` |
| Korean | `Avatour User and Best Practices Guide - KO.md` | `avatour.com/user-guide-ko` |

**Language buttons (EN / IT / ES / FR / DE / PT / TH / VI / ZH / KO):** on avatour.com the buttons are **Webflow elements on each page** (the guide itself is only the iframe content). Adding a language therefore means adding a button on **every** Webflow guide page, not only creating the new page. The standalone and print HTML files built by `build.py` also contain their own switcher, generated from the `LANGUAGES` list in `build.py`; it is not what visitors see on avatour.com.

---

## Adding a new language (checklist)

Used for Thai, Vietnamese, Chinese and Korean. Takes two pushes so that DeepL only translates the new language and the other languages are not re-sent.

**Before you start**
- Commit and push any pending edits to the English guide first, and wait for the green build in GitHub Actions. Otherwise those edits would be saved as already translated (in `EN-prev.md`) while the other languages never see them.
- The build commits its results back to the repository (`Auto-build: translate + generate HTML`). In GitHub Desktop always **Fetch origin** and **Pull origin** before replacing files and before every push, otherwise GitHub Desktop refuses with "Newer Commits on Remote".

1. **Check DeepL support** and the target-language code in the DeepL API documentation (for example `KO` for Korean; Chinese has two variants, `ZH-HANS` Simplified and `ZH-HANT` Traditional).
2. **Edit `build.py`:**
    - Add the language to the two dictionaries `DEEPL_TARGET_CODES` and `LANGUAGE_NAMES` (just above `run_auto_translate()`)
    - Add a column for the language to `deepl-glossary.csv` (the same text as in English in every row: `Avatour` and the two app names), unless DeepL has no glossaries for it (Thai has none; check the list of glossary languages in the DeepL API documentation)
    - Add an entry to the `LANGUAGES` list (`code`, `suffix`, `source`, `webflow`, `title`)
    - If the script is not Latin-based, add a Google Font that covers it to the `@import` line and to every `font-family` stack (done so far: Sarabun for Thai, Noto Sans SC for Chinese, Noto Sans KR for Korean). Vietnamese renders correctly with the existing Roboto stack.
3. **Push 1 — translate only the new language** (one single commit):
    - In `build.py`, comment out all other translation languages in `LANGUAGES` (the English entry stays active)
    - Delete `Avatour User and Best Practices Guide - EN-prev.md` locally (move it to the Trash in Finder), **not** as a separate commit on GitHub online: every push to `main` starts the build (`build-guide.yml` has no path filter), so a separate deletion commit would run a build with all languages still active and, without `EN-prev.md`, re-translate every language from scratch (cost, and existing translations are overwritten)
    - In GitHub Desktop, check the diff of `build.py` (the other languages must show as commented out with `#`) and that exactly two files are changed: `build.py` and the deleted `EN-prev.md`
    - Commit both together and push, wait for the green build, then check on GitHub that the new `- XX.md` file exists in `guide-source/` and contains the translation
4. **Push 2 — restore everything:** Fetch and Pull first. Then uncomment all languages in `build.py`, commit and push. The other languages are not re-translated.
5. **Webflow:**
    - Create the page `avatour.com/user-guide-xx` (duplicating an existing language page is the quickest way) with the iframe pointing to `.../dist/avatour-guide-embed-xx.html`, and make sure both `<head>` scripts (scroll coordinator and hash forwarding) are present
    - **Add the new language's button on every other guide page** (all existing languages), and on the new page mark its own button as the active one
    - **Publish.** A "Page Not Found" before publishing is expected.
6. **Check the live pages:** click through all language buttons, and for non-Latin scripts confirm the text renders correctly.
7. **Update this README** (language table, file listings, counts, cache note).

**Quality check:** DeepL output is good but not perfect. Have a native speaker skim a new language for tone and key UI terms before sending it to a customer.

---

## How the Webflow embed works

Each language has a dedicated Webflow page. The page contains an HTML embed with an iframe:

```html
<iframe
  src="https://stefan-hesse.github.io/test-repository/dist/avatour-guide-embed.html"
  width="100%"
  style="border:none; height:calc(100vh - 120px);"
  scrolling="yes">
</iframe>
```

> **Important:** The iframe height is `calc(100vh - 120px)` — this accounts for the Webflow navigation bars (~120px total) so the iframe fills exactly the visible area below the nav. The iframe scrolls internally; the guide's left sidebar ("Guide Sections") stays sticky within the iframe viewport.

For Italian use `avatour-guide-embed-it.html`, for Spanish use `avatour-guide-embed-es.html`.

**You never need to touch Webflow when updating the guide content.** Every push triggers a build and deploy automatically.

> **Cache note:** Changes to guide **content** (the Markdown source files) are always picked up immediately — no action needed. However, if you update `build.py` itself and the changes don't appear on `avatour.com/user-guide` after the build completes, GitHub Pages may be serving a cached version of the embed file.
>
> **Fix:** Add or increment a `?v=` number in the iframe `src` on all ten Webflow pages (EN, IT, ES, FR, DE, PT, TH, VI, ZH, KO), then publish Webflow:
> ```
> avatour-guide-embed.html?v=2
> avatour-guide-embed-it.html?v=2
> avatour-guide-embed-es.html?v=2
> avatour-guide-embed-fr.html?v=2
> avatour-guide-embed-de.html?v=2
> avatour-guide-embed-pt.html?v=2
> avatour-guide-embed-th.html?v=2
> avatour-guide-embed-vi.html?v=2
> avatour-guide-embed-zh.html?v=2
> avatour-guide-embed-ko.html?v=2
> ```
> Increment to `?v=3`, `?v=4` etc. on each subsequent `build.py` update. This is a rare operation — `build.py` changes are infrequent compared to content edits.
>
> **This will no longer be needed after the production migration to AWS S3**, which allows proper `Cache-Control` headers to be set on the embed files.

---

## Headings and anchors

### How deep to go with headings

The guide uses h1 through h4 as standard, with h5 acceptable for deeply nested technical specs (such as camera settings in section 5.3). The general rule:

| Level | Use for | Example |
|-------|---------|---------|
| `#` h1 | Page title only — once per file | `# Avatour User and Best Practices Guide` |
| `##` h2 | Main sections | `## 2. Avatour User Types` |
| `###` h3 | Subsections | `### 2.1 Meeting Attendees` |
| `####` h4 | Sub-subsections | `#### 2.1.1 Participant` |
| `#####` h5 | Deeply nested technical specs only | Camera settings sub-items in 5.3 |

**Avoid going deeper than h4 outside of section 5.3.** If you find yourself needing h5 elsewhere, consider restructuring the content instead — the sidebar only shows h2 and h3, so anything deeper is navigation-invisible anyway.

### What anchors are for

Anchors like `{#for-all-avatour-users}` on headings serve two purposes:

1. **Stable sidebar links** — without an anchor, the build script auto-generates one from the heading text. If you rephrase the heading, the auto-generated anchor changes and any existing links to it break. An explicit anchor stays stable regardless of how you rephrase the heading.
2. **Clean deep-link URLs** — lets you share a direct link like `avatour.com/user-guide#for-all-avatour-users` that reliably jumps to the right section.

**Important — always use the `avatour.com` URL for external links, never the GitHub Pages URL directly:**

```
✅ https://avatour.com/user-guide#421-workspaces
❌ https://stefan-hesse.github.io/test-repository/dist/avatour-guide-embed.html#421-workspaces
```

The `avatour.com/user-guide` page forwards the hash to the iframe automatically. Linking directly to the GitHub Pages URL bypasses the Webflow page entirely and will break if the hosting location ever changes.

**Anchors are only needed on h2 and h3 headings** — specifically those you want to link to externally or that appear in the sidebar. H4 and deeper do not need anchors.

Rules for anchor IDs: lowercase only, hyphens instead of spaces, no special characters, unique within the file.

```markdown
## Web Console Overview {#web-console-overview}
### 4.1 Getting Started {#getting-started}
```

---

## Basic Markdown rules

| What you want | What you type |
|---------------|--------------|
| **Bold text** | `**Bold text**` |
| *Italic text* | `*Italic text*` |
| `Code or UI label` | `` `Code or UI label` `` |
| [Link text](URL) | `[Link text](https://example.com)` |
| Heading 1 (page title, once only) | `# Page Title` |
| Heading 2 (main section) | `## Section Name` |
| Heading 3 (subsection) | `### Subsection Name` |
| Heading 4 (sub-subsection) | `#### Sub-subsection` |
| Horizontal rule / divider | `---` |

---

## ⚠️ The rules that matter most

### 1. Always put a space after `#` in headings

✅ Correct:
```markdown
## For All Avatour Users
### How to Join
```
❌ Wrong — heading not recognised, anchor ID shows as raw text:
```markdown
##For All Avatour Users
###How to Join
```

### 2. Never indent regular text

Any line indented by 4+ spaces or a tab becomes a grey monospace code block.

✅ Correct — all text at the left margin:
```markdown
You can join from any desktop, laptop, or smartphone.

- Item one
- Item two
```
❌ Wrong — indented text becomes a code block:
```markdown
    You can join from any desktop, laptop, or smartphone.
```

**Fix in MacDown:** Select the affected lines and remove the leading spaces or tabs manually.
**How to spot it:** Any unexpected grey monospace box in MacDown's preview = something is indented.

### 3. Blockquotes must start at the left margin

✅ Correct:
```markdown
> **Note:** Do NOT use the Avatour iOS / Android apps for joining meetings.
```
❌ Wrong — indented `>` becomes a code block:
```markdown
    > **Note:** Do NOT use the Avatour iOS / Android apps for joining meetings.
```

### 4. Use 4 spaces per indent level for nested lists

The pipeline uses the Python `markdown` library, which requires exactly **4 spaces per indent level**. MacDown is configured to match this, so what you see in MacDown's preview is exactly what renders on the website.

- Level 1 (top): 0 spaces
- Level 2 (children): 4 spaces
- Level 3 (grandchildren): 8 spaces

✅ Correct:
```markdown
- **Quick Capture**: Adjust your settings...
    - **Resolution**: Choose a resolution.
        - **4k** - Standard quality.
        - **6k** - Experimental.
    - **Target Frame Rate**: Adjust fps.
```
❌ Wrong — 2-space indent; parser treats children as continuation text:
```markdown
- **Quick Capture**: Adjust your settings...
  - **Resolution**: Choose a resolution.
    - **4k** - Standard quality.
```

No blank lines are needed between a parent item and its children — the 4-space indent is sufficient.

### 5. Bullet lists: use `-`, keep them tight, leave a blank line before the first bullet

- **Use `-` for bullets**, not `*` or `+`. `-` is the style used throughout the guide and in all translations so far.
- **No blank lines between the bullets of one list** (a "tight" list). Blank lines between bullets make a "loose" list in which every item becomes a paragraph with extra spacing. The guide uses tight lists; section 6 was brought in line in November 2026.
- **Leave a blank line before the first bullet** (after a paragraph, a heading or a bold label such as `**Before the walkthrough**`) and after the last bullet. The Python `markdown` library the build uses does not start a list directly after a paragraph line, so without that blank line the bullets can end up inside the paragraph. Check the MacDown preview if in doubt.

✅ Correct:
```markdown
**Before the walkthrough**

- Always use an external Bluetooth audio device.
- Plan the route you want to walk.
```
❌ Wrong — `*` bullets and blank lines between the bullets:
```markdown
**Before the walkthrough**

* Always use an external Bluetooth audio device.

* Plan the route you want to walk.
```

---

## Section anchors

The left sidebar ("Guide Sections") is generated automatically from your headings — no manual maintenance needed. Anchors are optional but recommended for clean short URLs:

```markdown
## Web Console Overview {#web-console}
```

Rules: lowercase, hyphens only, no spaces, unique within the file.

---

## Callout boxes

```markdown
> **Note:** Do NOT use the Avatour iOS / Android apps for joining meetings as a participant.
```
```markdown
> **Tip:** Enable Show Bitrate in Settings to diagnose connectivity issues.
```
```markdown
> **Admin only.** This section is only visible to Admin Users.
```

The three standard labels are **Note**, **Tip**, and **Admin only**. They render with an orange left border.

---

## Numbered steps

```markdown
1. Open your preferred browser and go to [avatour.live](https://avatour.live)
2. Enter your name and the meeting code.
3. Click **Join** to enter the meeting.
```

---

## Tables

```markdown
| Column 1 | Column 2 | Column 3 |
|----------|----------|----------|
| Row 1    | Data     | Data     |
| Row 2    | Data     | Data     |
```

Header row renders automatically with the dark blue Avatour background. Only use tables for actual tabular data — never for layout.

---

## Adding a screenshot

Screenshots go BELOW the paragraph that introduces them, with a caption immediately after:

```markdown
Click **Workspaces** in the navigation menu to open the workspace list.

![The Avatour Web Console workspace list](https://res.cloudinary.com/avatour/image/upload/avatour/guide/screenshots/FILENAME.png)
*The workspace list showing all available workspaces*
```

**Cloudinary path:** `avatour/guide/screenshots/`
**Filename rules:** lowercase, hyphens, descriptive — e.g. `web-console-menu.png` not `screenshot1.png`

**To update an existing screenshot — always use Replace, never re-upload:**

If you use the regular Upload button, Cloudinary appends a random suffix (e.g. `web-console-menu_x4rtko.png`) which breaks the link in your guide.

1. Go to Cloudinary → `avatour/guide/screenshots/`
2. Find the existing file
3. Click the **three-dot menu (⋯)** → **Replace**
4. Upload your new screenshot
5. Cloudinary keeps the exact same URL — the guide updates automatically

**Refresh MacDown after replacing:** Press **Cmd+R** to reload — if that doesn't work, close and reopen the file.

**Image delivery is optimized automatically — no action needed:** paste plain Cloudinary URLs exactly as Cloudinary gives them (no transformation flags). `build.py` automatically rewrites every `res.cloudinary.com/avatour/image/upload/...` URL to add `f_auto,q_auto` (auto format + auto quality) when it generates the HTML in `dist/`. This typically shrinks a 1–3MB screenshot PNG down to well under 200KB with no visible quality loss, and applies across all languages and all three output formats (standalone, embed, print) every time the guide is built. You never need to add these flags yourself — doing so manually would just be redundant, since the build script skips URLs that already have `f_auto` set.

**Resizing or cropping one specific screenshot:** most screenshots should stay as plain `![alt](url) *caption*` markdown — they render full-width automatically. But some screenshots (e.g. a narrow floating toolbar/pill, captured at a much taller aspect ratio than the surrounding full-width toolbar screenshots) look oversized or out of proportion at full width. For those, use a raw HTML `<img>` tag instead, with an inline `style` matching the guide's standard look:

```html
<img src="https://res.cloudinary.com/avatour/image/upload/c_fill,g_auto,w_480,h_120/avatour-screenshot-example_xxxxx.png" alt="Description of the screenshot" style="width:50%; display:block; border:1px solid #DDE5EA; border-radius:6px; margin:20px 0 4px;"> *Description of the screenshot*
```

Adjustable parts:
- `c_fill,g_auto,w_480,h_120` *(optional)* — Cloudinary crop/resize. `c_fill` crops+resizes to exactly fill `w`×`h`; `g_auto` lets Cloudinary's AI pick the important content to keep. Omit this whole segment (just use the plain URL) if you don't need to crop, only resize the display.
- `width:50%` — display size as a % of the article column. This is what controls the rendered height relative to other images — lower the % to shrink it further, raise it to make it bigger.
- `border`, `border-radius`, `margin` — copy these as-is; they match the guide's standard screenshot styling (`--border` color, 6px corners, standard spacing). Use `margin:20px 0 4px` (no `auto`) to keep it left-aligned like a normal paragraph, or `margin:20px auto 4px` to center it instead.

**Test any new Cloudinary transformation URL directly in a browser tab first** (paste just the image URL on its own), before adding it to the guide — this confirms the crop/resize actually works and looks right, and shows you Cloudinary's own error directly if something's invalid, rather than debugging through a full guide rebuild.

**Why raw HTML instead of Markdown + `{: .class }`:** Python-Markdown supports an `attr_list` extension that lets you attach a CSS class or style to a markdown image (e.g. `![alt](url){: .some-class }`), and `build.py` does have this extension enabled. But MacDown's own live preview uses a different, simpler Markdown engine that doesn't understand this syntax — it just prints `{: .some-class }` as literal text instead of applying it, even though the final built guide renders it correctly. Plain raw HTML (as above) is understood by every Markdown renderer, including MacDown's preview, so it gives accurate WYSIWYG feedback while editing *and* works identically in the final build. Stick to raw HTML for any one-off styling like this rather than `{: ... }` attribute lists.

---

## What NOT to do

| ❌ Don't | ✅ Do instead |
|---------|--------------|
| `##Heading` without a space | `## Heading` — always a space after `#` |
| Indent text with spaces or Tab | Start all text at the left margin |
| Indent a `>` blockquote | Start `>` at the left margin |
| Use tables for layout | Only use tables for actual tabular data |
| Re-upload a screenshot to Cloudinary | Use the Replace workflow — keeps the URL stable |
| Manually edit the sidebar | It is auto-generated from your headings |
| Edit files in `dist/` | They are rebuilt automatically — changes will be overwritten |
| Edit the IT, ES, FR, DE, PT, TH, VI, ZH or KO Markdown files | They are auto-generated — changes will be overwritten on the next build |
| Edit `EN-prev.md` | Auto-generated snapshot — do not touch |

---

## Saving as PDF

Open `avatour-guide-print.html` (or `-it` / `-es`) in **Chrome** (not Safari or Firefox).

Press **Cmd+P**, then set:

| Setting | Value |
|---------|-------|
| Destination | Save as PDF |
| Paper size | A4 |
| Margins | **Default** |
| Headers and footers | **Off** |
| Background graphics | **On** |

> **Note:** Margins must be **Default** — this activates the CSS page margins and page numbers built into the guide.

> **Note:** Turn off Chrome's built-in headers and footers — the guide already has its own running header and page numbers.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---------|-------------|-----|
| Grey monospace code block (unintended) | Text or `>` is indented | Select in MacDown and remove leading spaces/tabs |
| Anchor ID showing as text in heading | Missing space after `##` | Add space: `## Heading` |
| Blockquote showing as code | `>` is indented | Move `>` to the left margin |
| Screenshot not updating in MacDown | Image cache | Cmd+Shift+R, or quit and reopen |
| Build fails in GitHub Actions | Error in MD file | Check Actions log for the error line |
| Sidebar link doesn't jump to section | Anchor mismatch | Check `{#anchor-id}` matches exactly |
| Italian/Spanish page not loading | Wrong filename casing | Must be lowercase: `avatour-guide-embed-it.html` not `-IT.html` |
| Translation skipped | No sections changed vs EN-prev | Normal if only `build.py` or non-content files were changed |
| IT/ES/FR content looks wrong after a build | Previous bad translation in files | Delete `EN-prev.md` on GitHub and re-run — forces full re-translation |
| French page not loading in Webflow | iframe src not updated | Add `avatour-guide-embed-fr.html` to the Webflow FR page |

---

## Pipeline technical notes (`build.py` and the workflow)

This section records how the GitHub Actions workflow behaves and deliberate changes to `build.py`, with the reasons, so future maintainers understand the setup.

### GitHub Actions workflow (`.github/workflows/build-guide.yml`)

How it behaves (read from the workflow file, November 2026):

- **Triggers:** every push to `main` (there is no path filter, so any commit starts it, including a commit that only deletes or edits another file) and a manual **Run workflow** button (`workflow_dispatch`). A manual run with an unchanged `EN-prev.md` rebuilds the HTML without translating anything.
- **Steps:** checkout → Python 3.11 → `pip install markdown pymdown-extensions python-frontmatter anthropic` → two debug steps → `python guide-source/build.py` (with `DEEPL_API_KEY` from the repository secrets) → commit and push the results → upload `dist/` as a build artifact.
- **The build commits back to the repository:** it runs `git add dist/ guide-source/` and pushes a commit named `Auto-build: translate + generate HTML [skip ci]`. This is why GitHub Desktop must **Fetch and Pull** before you push again.
- **Leftovers from an earlier setup:** `anthropic` is still installed and a "Debug env" step still checks an `ANTHROPIC_API_KEY` secret, although translation now uses DeepL. They are harmless (the debug step only prints whether the key is set and its length) but can be removed in a future clean-up.
- **Node.js 20 deprecation warning:** GitHub reports that actions such as `actions/upload-artifact@v4` target Node.js 20 and are being forced onto Node.js 24. The workflow file has no `node-version` setting, so the fix would be to update the action versions (`checkout`, `setup-python`, `upload-artifact`) to releases that support Node.js 24, after checking the current versions on GitHub. Not urgent.
- **Second workflow:** `test-deepl-glossary.yml` is started manually only (Actions → Test DeepL glossary). It never commits anything. It shows the same Node.js 20 warning for `checkout@v4` and `setup-python@v5`.

### DeepL calls, glossary and brand-name check (added 15 November 2026)

- **DeepL calls:** one helper (`deepl_http`) handles all DeepL requests. It retries HTTP 429 and 5xx with waiting times of 2, 4 and 8 seconds and never retries 400 or 456, as DeepL recommends. The API address can be overridden with the environment variable `DEEPL_API_URL` (used by the tests; also handy for the Free plan).
- **Glossary:** one glossary per language (DeepL v3 glossary endpoints, source `en`, target = the root language code, for example `pt` for PT-BR and `zh` for ZH-HANS). Created once per CSV content, found again by name on later builds. Translation requests then carry `glossary_id` and `source_lang=EN`; if DeepL answers 400 the request is repeated without the glossary.
- **Only when something is translated:** glossaries are checked or created only in builds in which at least one English section changed. A normal build without translation makes no glossary calls.
- **Brand-name check:** `run_glossary_qa()` runs in every build (Step 1b), reads only local files and makes no API call.
- **Language tables:** the DeepL code and display name of each language moved out of `run_auto_translate()` into the module-level dictionaries `DEEPL_TARGET_CODES` and `LANGUAGE_NAMES`, so that the live check script uses the same values.

### `normalise_list_indent` — removed (September 2026)

An earlier version of `build.py` contained a function called `normalise_list_indent` that doubled all list indentation (2 spaces → 4, 4 spaces → 8, etc.). It was intended to allow 2-space indented lists in the source MD. This caused two problems:

1. If the source already used 4-space indents, they were doubled to 8, breaking nested list rendering.
2. The MacDown preview no longer matched the website, making it impossible to author the guide reliably.

**Fix:** The function was removed entirely. The pipeline now passes the MD source to the `markdown` library unchanged. Authors use 4-space indentation (matching the Python `markdown` library's default), and MacDown is configured to match. What you see in MacDown = what renders on the website.

### `sane_lists` extension — removed (September 2026)

The `sane_lists` extension was active in the `markdown` library configuration. It enforces stricter list parsing rules and required blank lines between a parent list item and its children to recognise nesting correctly. This conflicted with standard Markdown behaviour and with MacDown's rendering.

**Fix:** `sane_lists` was removed from the extensions list. Nested lists now work without blank lines between levels, consistent with MacDown and standard Markdown.

---

## Ideas considered but not built

**Search field in the user guide (November 2026).** A search box in the embedded guide was designed, built and tested in a simulated browser (50 automated tests), but never deployed or committed, because an AI help assistant is being developed instead. The approach, if it is ever wanted again: a client-side search of the headings and text of the current language page, pinned at the top right inside the iframe (the embedded page is built for a fixed-height frame, so fixed elements stay visible while the guide scrolls inside it), with no Webflow changes needed. A search box in the Webflow button row was discussed as an alternative; it would need the box and an extended `<head>` script on every Webflow guide page, and a message between the Webflow page and the frame because the frame cannot be read from the Webflow page.

---

## Production migration — pending (Prasad)

The current setup on Stefan's personal GitHub account (`test-repository`) is a test environment. When ready to move to production:

1. Create a repository in **Bitbucket** (Avatour's company standard)
2. Convert `build-guide.yml` to a **Bitbucket Pipelines** file (`bitbucket-pipelines.yml`) — same logic, different syntax
3. Add `DEEPL_API_KEY` as a Bitbucket Pipelines secret (same key as in GitHub Actions)
4. Host the embed files on **AWS S3** instead of GitHub Pages
5. Update the ten iframe `src` values in Webflow to point to the new S3 URLs

Everything else — the English MD source file, `build.py`, MacDown workflow, and Cloudinary screenshots — moves across unchanged.

**Planned post-migration enhancements:**

- **Glossary for User Guide** — detailed internal glossary with hover tooltips on terms throughout the guide. Source files from previous work are available.

---

*Questions? Contact Stefan or open an issue in the GitHub repository.*

*This file: `guide-source/GUIDE_README.md`*
