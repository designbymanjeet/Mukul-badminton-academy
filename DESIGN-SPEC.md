# Design spec: Mukul Badminton Academy

## What could and could not be verified
Reference: breakpoint-club.com. Only its text and structure could be read. Its stylesheet, visuals and motion could not be inspected, and the Awwwards page could not be fetched.
So **layout order is observed**. Colours, fonts, sizes, spacing, motion timing and breakpoints below are **new choices for this build**, not measurements of the reference.

## Layout
Observed order: menu and booking button, 0% loader, welcome hero with location and court count, large statement line, club intro with four facts, coaches, membership, FAQ, reviews, tournaments, draggable gallery, closing call to action, footer (Visit, Hours, Club, Contact, Legal).

This build: loader, header, hero, statement, ticker, about + four facts, coach, training levels, results, gallery, FAQ, closing call to action, contact footer.
Removed on request: memberships, fees, reviews.

- 12-column feel, max width 1360px, side gutter clamp(16px, 4vw, 56px)
- Spacing scale: 4, 8, 16, 24, 40, 64, 104, 168px
- Header: fixed, transparent over the hero, solid off-white after 40px, hides on scroll down and returns on scroll up
- Footer: contact columns, then an oversized wordmark

## Typography
| Role | Family | Size | Weight / leading / tracking |
|---|---|---|---|
| Display | Barlow Condensed (matches the logo) | 56 to 200px | 700 / 0.9 / -0.005em |
| Heading accent | Instrument Serif italic | 1.04em of heading | 400 |
| Subheading | Barlow Condensed | 28 to 48px | 600 / 1.0 |
| Body | Barlow | 17 to 19px | 400 / 1.6 |
| Nav, buttons | Barlow | 15px | 600 |

The reference text marks italic phrases inside headings; that rhythm is kept.

## Colour (sampled from the academy logo)
| Token | Hex | Use |
|---|---|---|
| Off-white | #F5F6F1 | main background |
| Deep green | #003C1D | text, dark sections |
| Court green | #10995A | graphics, highlights |
| Button green | #0B7A46 | buttons (better contrast with white) |
| Shuttle red | #C8433D | small accents |
| White | #FFFFFF | text on dark |
Button hover: #003C1D. On dark sections hover: #FFFFFF with deep green text.

## Imagery
Real academy photos, natural colour. Hero is full-bleed with a deep green gradient for legibility. Ratios 4:5, 3:4 and 16:9. Radius 6px, no borders or shadows.

## Motion
| Effect | Trigger | Timing |
|---|---|---|
| Loader counter 0 to 100, panel lifts | first visit in a session | 1.1s count, 0.8s lift, cubic-bezier(.76,0,.24,1) |
| Hero photo settles, title lines rise | after loader | 1.6s / 0.9s, cubic-bezier(.16,1,.3,1) |
| Statement words fill in | scroll position | linked to scroll |
| Photo parallax | scroll | up to 8% travel |
| Heading reveal | enters viewport | 0.9s |
| Ticker | always, pauses on hover | 32s loop |
| Round "View" cursor over gallery | mouse only | follows pointer |
| Gallery pan and jump | drag or button | 0.6s |
| FAQ open | click | 0.35s |
All motion is switched off for visitors who ask for reduced motion.

## Responsive
- 1024px and below: two-column sections tighten
- 760px and below: menu becomes full-screen overlay, sections stack, hero uses a taller crop, gallery becomes swipeable
- 420px and below: footer becomes one column
