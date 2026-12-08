# Phil Brach · The Final Gift — homepage mockup

Homepage draft for Phil Brach’s book *The Final Gift: A Spirituality of Estate Gift Planning* (Sophia Institute Press, February 16, 2027).

Live draft: https://gabyurdanetar.github.io/phil-brach-final-gift/

Static site, no build step and no dependencies: `index.html` (home), `work-with-phil.html` (interior page), `styles.css`, `main.js`, `assets/`.

## Direction (from the client’s design notes)

- Serious, contemplative tone; generous white space. References the client liked: oliverburkeman.com/fourthousandweeks and holymomentsbook.com.
- Motion is gentle and purposeful (round 2 notes): each block eases in as you scroll, the cover tilts slightly toward the pointer on hover, the parish stack fans out, and the pledge seal settles like a stamp. All of it switches off with prefers-reduced-motion.
- No eyebrow labels; “Phil Brach” set as a serif wordmark.
- Cardinal Dolan’s “The widow’s mite has not been repealed” sits right after the hero, set large.
- The Final Gift Pledge carries its own seal (inline SVG, reusable as a badge); a dedicated bulk-orders section supports the parish mission.
- Top navigation: The Final Gift · The Pledge · Work with Phil · Buy the Book.
- Web design round 2 (due 12/16): “commitment” language (the concept keeps the name The Final Gift Pledge); endorsement blurbs on the homepage; Work with Phil splits speaking and consulting into distinct contact options, lists talk titles and leaves room for recordings.
- The author portrait frame is a placeholder until headshots arrive.

## Sections

**Home:** Hero (cover + headline) · Cardinal Dolan quote · The idea in brief · The book (with “Inside the book”) · The Final Gift Pledge · Praise (endorsements) · Bulk orders for parishes · Work with Phil teaser · Email signup · Footer

**Work with Phil:** Intro · Speaking and Consulting · Past talks (recordings placeholder) · About Phil (full bio, career) · Inquiry form (speaking / consulting) · Footer

## Mockup conventions

- **Show draft notes** (bottom right) reveals open questions: primary CTA, pledge wording, Cardinal Dolan approval, bio confirmation.
- Links to pages that don’t exist yet point to sections on this page.
- The newsletter and inquiry forms validate input but send nothing.
- `noindex, nofollow` is set while this is a draft.

## Run locally

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```
