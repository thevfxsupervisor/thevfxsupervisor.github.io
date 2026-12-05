---
type: plan
title: Site restructure, one door per visitor
status: CURRENT (branch restructure-1205, not deployed)
timestamp: 2026-12-05
---

# Site restructure, 5 Dec 2026

**Why.** Someone asked to see Geoff's reel and it took an embarrassingly long time to find. On the live
site the top menu is Projects, Daily, Notes, About, Work with me (no Reel), and on the home page the reel
sits after the hero, the credit carousel and nine project cards. Geoff: "Full restructure now based on our
current job search needs and personal branding priorities."

**The idea: one door per visitor.**

| Visitor | Door | Where it leads |
|---|---|---|
| VFX hirer (supervisor / producer roles) | Watch the reel | Reel (plays in place on home, or /reel/), then credits on /about/ |
| AI-in-production hirer | See my AI work | /ai-work/ (from his AI one-pager), then /notes/ as proof |
| Buyer (business or show) | Products and Work with me | LongLens, Breakdown Studio, /work-with-me/ |

## Menu

- **Before:** Projects, Daily, Notes, About, [Work with me]
- **After:** Reel, AI work, Projects, Notes, About, [Contact]
- Phone: the five links keep their own row (every section reachable); the Contact button sits in the
  brand row (same mechanism the old Work with me button used).

## Home page order

| Before | After |
|---|---|
| 1. Hero (Breakdown Studio + Work with me buttons) | 1. Hero: name, positioning, **Watch the reel** + **See my AI work** |
| 2. Credit carousel | 2. **Reel**, plays in place (first phone screen) |
| 3. Nine project cards incl. course and about | 3. Three doors: hiring for VFX, hiring for AI, buying |
| 4. Reel | 4. Credit carousel |
| 5. Course call to action | 5. Products and case studies (cards) |
|  | 6. Get in touch (email, Work with me) |

## Sitemap, before and after

| URL | Before | After |
|---|---|---|
| / | home | home, restructured |
| /reel/ | footer only | **top menu** + home hero |
| /ai-work/ | did not exist | **NEW**, top menu, indexed |
| /ai-operations/ | unlisted AI page (on the PDF one-pager) | **redirect to /ai-work/** (URL keeps working) |
| /contact/ | did not exist | **NEW**, top menu button |
| /projects/, /projects/* | top menu | top menu, unchanged |
| /notes/, /notes/* | top menu | top menu, unchanged |
| /about/ | top menu | top menu; contact line updated for the job search |
| /work-with-me/ | top menu button | home doors, contact page, footer; page unchanged |
| /daily/ | top menu | **footer** (still live, LongLens keeps publishing it) |
| /course/ | footer + home card | footer (home card cut) |
| /longlens/, /privacy/, /thanks/, overscan redirects | as before | as before |

## What moved

- Reel: from the bottom of home to directly under the hero, and into the menu.
- AI work: the unlisted /ai-operations/ page becomes /ai-work/, indexed, in the menu. The old URL redirects
  (it is printed on the AI one-pager PDF, so it must keep working).
- Daily: top menu to footer.
- Work with me: top menu button to home doors, contact page and footer. Contact takes the button slot.

## What was cut

- Home: the course card and the about card in the project grid (the doors and the menu cover them).
- Home: the course-focused closing call to action, replaced by Get in touch.
- AI work page: "(Canadian citizen)" in the intro (no residence wording on the site) and the old YouTube
  reel link (now /reel/).
- About: "I contract internationally through Wangle Media" in the contact line (replaced by what he is
  open to now).

## Redirects

- /ai-operations/ to /ai-work/ (meta refresh + canonical, noindex). No other URL moved.

## Not done, for the executive

- The site contact address stays geoff@thevfxsupervisor.com everywhere. The 4 Dec ruling says AI roles
  use geoff@geoffreyhancock.com on applications; both land in the same inbox. Swap on /ai-work/ if wanted.
- Phone number: removed from the whole site (Geoff, 5 Dec, commit 255e14e on main; grep for +45,
  21 20 59 99, 21205999 and tel: is zero after build).

## Round 2 (Geoff's preview notes, 5 Dec)

- Home: the three "doors" blocks and their "Find what you came for" eyebrow are gone. In their place
  a proof strip: three real results, no eyebrow, each worded as on the page that proves it and linking
  there (credits on /about/, Breakdown Studio's 9,188 checks, LongLens's 52 issues note). The hero
  buttons are the doors.
- /ai-work/: LongLens, Breakdown Studio, link-session and SignalBox link to their pages on first
  mention. storage-library is not mentioned on that page, so it has no link.
- BRIO and Permafrost are not named on /ai-work/ (public repo; lower claim). The 2025 pipeline work is
  described in general terms only.
