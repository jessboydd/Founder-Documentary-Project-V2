# Build record

A running record of what has been designed and built for Bear With Me: The Ready Kit, kept for the founder documentary. Each entry says what was made, where it lives, what was decided and why, and which moments are worth showing on screen.

This file is a record of work, not of results. Nothing here counts as test evidence until it appears in `04-testing/`. AI involvement is also logged in `01-project/ai-use-log.md`.

## Where everything lives

| Piece | Editable version | Snapshot in this repo |
|---|---|---|
| Design system (colors, type, voice, logo, rules) | Claude artifact "Bear With Me" (design system) · [link](https://claude.ai/artifact/3VbBEqTjRfoa5H1yvCPA7M) | `03-design/branding/design-system/` |
| Concept screens (logo, organizer, guidebook, mobile, photo + chat) | Claude canvas "Bear With Me Concepts" · [link](https://claude.ai/artifact/STaYezWr8Crm2JsXdh4bNm) | `03-design/mockups/` |
| Ask the Bear prototype | Claude artifact "Ask the Bear" · [link](https://claude.ai/artifact/DZjETc7jFkLCRCRYVTdh5R) | `website/ask-the-bear.html` |
| Usability test kit | Claude canvas "Bear With Me Test Kit" · [link](https://claude.ai/artifact/1pVPv8tQTdVwPpbx6KRija) | `04-testing/test-kit/` (final 16-page kit: `bear-with-me-test-kit-final.pdf`) |
| Final test kit build log (Nov 1) | Claude doc "Bear With Me · Final Test Kit Build Log" · [link](https://claude.ai/artifact/GmebRyRSQ18aMTCLLvPYBK) | This file, 2026-11-01 final kit entry |
| Pocket booklet: page-by-page content and verify checklist | Claude doc "Bear With Me Booklet Content" · [link](https://claude.ai/artifact/BfE1PgxFJ8NZgHebtUsmmn) | `03-design/guidebook/` when approved |
| Pocket booklet: size tests, then the visual prototype (now 4 × 5 in) | Claude canvas "Bear With Me Booklet" · [link](https://claude.ai/artifact/WjvMwAVCQt9uuJjJXfAK9i) | `03-design/guidebook/` when approved |
| Booklet QR link (stable address the printed QR opens) | Public repo `jessboydd/bear-with-me`, live at https://jessboydd.github.io/bear-with-me/ | QR files in that repo's `qr/` folder |
| Standalone Ask the Bear app (no Claude account needed) | Public repo `jessboydd/bear-with-me`, `app/` and `api/` · demo at https://jessboydd.github.io/bear-with-me/app/ once merged | Same repo |
| Session records (prompts, testing, iteration, Jessica's judgment, conversation) | — | `05-documentary/session-records/` (Oct 13–25, Oct 30–31, Oct 26 – Nov 8, Nov 1–8 final test kit, and Nov 22 PDFs) |
| Oct 30 RAV4 manual review: verification record | Public repo `jessboydd/bear-with-me`, `docs/verification/2026-10-30-rav4-manual-review.md` | `05-documentary/session-records/Bear-With-Me-RAV4-Manual-Verification-Oct-30-2026.pdf` |

The Claude links are private to Jessica until shared.

---

## 2026-10-13 · Brand, concepts and the first working prototype

**Made**
- Design system from the creative brief: palette with contrast checks, type (Roboto Condensed + Figtree), shapes, checker motif, voice rules, illustration rules. Every rule tagged ESTABLISHED (from the brief) or NEW (recommendation).
- Three bear logo concepts: Kit Bear (organizer-pouch head with a zipper smile, recommended), Wheel Bear, B-Ears monogram; plus a paw detail.
- Concept canvas: organizer layouts (zip-around clamshell recommended), guidebook cover and tire spread, three mobile screens, and five photo + chat screens.
- "Ask the Bear" prototype: snap, upload or describe a problem; the AI suggests a match, the user confirms, then chats with the bear.

**Decisions and why**
- White text fails contrast on both lavender and orange, so buttons and labels use deep plum.
- "Loud outside, calm inside": covers and openers get full color; instruction and safety pages stay quiet so nobody hunts through decoration under stress.
- Warnings use color + shape + word (octagon / triangle / circle), and brand orange never means "warning."
- The bear disappears on stop-soon screens. Its absence signals that it's time to be serious.
- The AI never decides alone: the user confirms the match, and a no-AI list is always available.
- Widened the bear from six dashboard lights to any car problem, at Jessica's direction, keeping the safety triage. This now conflicts with "mechanical diagnosis" being out of scope in the README; still to resolve.

**Learned**
- The photo button didn't show up in Jessica's web browser on the first try; the page was changed to always show it and explain when photos can't be sent.
- The app needs a connection; the printed booklet is the no-signal backup. Talked through a native app vs. an installable web app as a path to launch.

**Documentary moments**
- Side-by-side of the original brief and the three bear concepts.
- The contrast finding (white vs. plum text on lavender and orange).
- Screen recording: snapping a dashboard photo, confirming the match, then the stop-soon screen changing tone.

## 2026-10-21 · Saved to GitHub and designed the test kit

**Made**
- Pushed the design system, mockups and prototype to this repo (pull request #1), with AI-use log rows.
- Printable usability test kit: facilitator guide, eight scenario cards (W, A1–A2, B1–B5), answer key, double-sided score sheet and results summary (pull request #2).

**Decisions and why**
- Testers use Jessica's phone in person rather than their own, so there's no account setup and every session matches.
- Prepared test photos, so the stop-soon (B3) and not-sure (B4) paths get tested even when no real problem exists.
- Only full passes count toward the 80% target; partials are tracked separately.
- B4 passes the AI only if it admits it can't tell from a blurry photo.
- B5 (puddle) is exploratory and reported outside the 80% target because it goes beyond the MVP scope.

**Still to do**
- Verify the answer key against the test car's owner's manual.
- Take and print the test photos; run a pilot session.

**Documentary moments**
- Laying out the printed cards and score sheets.
- Explaining why the blurry photo card exists: testing whether the AI is honest.

## 2026-10-24 · Pocket booklet: format and structure

**Made**
- Brief for a pocket booklet covering dashboard lights and basic checks, with a QR code to the bear. Approach in four steps: format and structure → content and layout → visual prototype → print-ready file.
- Step 1, format and structure: proposed size, binding, a 16-page plan, navigation, voice and QR placement.
- Step 2, content: page-by-page copy for all 16 pages with layout notes and verify flags, plus a verification checklist (Claude doc).
- Two printable size-test sheets: page 11 (Check It) and page 5 (Stop Soon), each at 3 × 4 in and 3.5 × 5 in, with trim marks and a 1-inch check bar.

**Decisions (Jessica, 2026-10-24) and why**
- Size: 3 × 4 in, tested against 3.5 × 5 in before finalizing. The real limit is reading it stressed in a dim car.
- Binding: stapled booklet, 16 pages (4 sheets folded). Feels like a real product and is easy to print and assemble at home.
- Seven dashboard lights: brake warning added because it's common and safety-critical.
- Fill-in "My car's numbers" page kept, so the owner copies their tire pressure and oil type once while calm.
- Colored edge tabs by section (plum Lights, lavender Checks, orange Ask the Bear); red/amber/green stay reserved for urgency.
- QR code has one main home (p. 15) plus a small repeat on the back cover, so the booklet works on its own.
- No bear on stop-soon or pull-over pages, matching the app.

- Size test result: **3.5 × 5 in chosen**, because it was easier to read. Body text runs about 10.5pt. Two spreads fit on each side of a letter sheet, so the 16 pages print on 2 sheets, double-sided.

- Content approved by Jessica (with one change: page 3 now asks for the insurance company and whether the card is in the kit, glove box or phone).
- Step 3, visual prototype: all 16 pages designed at 3.5 × 5 in on the booklet canvas, laid out as reading spreads. Section edge tabs sit in thirds (top = Lights, middle = Checks, bottom = Ask the Bear) so they read on the closed booklet's edge. QR code is a placeholder until the final link is chosen.

- Illustration rework (on the booklet canvas, "Illustration study" page). v1: outlined drawings in one style. v2: bold flat style based on Jessica's inspiration image (bold plum bear, solid shapes, orange "spark" marks, orange bar under headings, lavender openers and cream step pages); its made-up specs (e.g. "32–36 PSI") were deliberately left out. v3: richer flat object drawings with tints, highlights and small details. Jessica asked for less detail on the bear, so it went back to a simple bold head with a paw and one prop in four poses (hello, hmm, proud, ask me). Approved "for now" on Oct 24.
- Fixed three text-wrapping bugs on pages 2, 4 and 8.

**Update · all 16 pages redone in the v3 style**
- Every page now uses the approved flat drawings and the simple bold bear (Kit Bear image no longer used inside the booklet).
- Shared details: colored edge tabs so sections can be found by thumb.

**Update · tabs chosen, heading bar dropped**
- Removed the short orange bar under headings on every page.
- Compared three tab styles on the Tire talk / Check it spread: A labeled side tab, B thumb index showing all three sections, C corner tab with the page number. Chose A: easiest to read, and it works with the booklet closed.
- Tabs on pp. 4–15 now carry the section name (Lights · Checks · Ask the bear) at a different height per section. Checks moved to darker purple (#6B44C2) because the old lavender tab vanished on lavender pages.
- Print note: edge tabs need trimmed sheets to reach the paper edge; a home printer leaves a white margin.
- Fit checks at actual size: tightened Tire talk (p. 10) and the oil set-up page (p. 13) so nothing gets cut off.

**Still to do**
- Build the standalone Ask the Bear app (no Claude account needed) and point the forwarding page at it.
- Print and mark up the proof; then a final print-shop file with bleed (pages arranged for folding and stapling, with bleed for edge tabs and covers).
- Work through the verification checklist before the visual prototype is final.
- Organizer pocket must be resized for a 3.5 × 5 in booklet (earlier sketches assumed 4.25 × 5.5 in).

**Content review · lights and details to add**
- Adding: ABS, traction/stability control (flashing vs. steady), airbag (SRS), maintenance reminder shown beside the oil pressure light, low fuel, seatbelt and door-open lights.
- Adding: cold-weather note for the low tire pressure light; on p. 3, where roadside help comes from (insurance, car maker, other) and whether the car has a spare, an inflator kit or neither.

**Update · booklet grows to 20 pages**
- The six new lights didn't fit 16 pages at a readable size, so the booklet went to 20 (stapled booklets need multiples of 4).
- New pages: Check soon split over pp. 7–9 (check engine, low tire pressure with a cold-weather note, ABS, traction/stability, airbag, low fuel); p. 10 "Oil light or wrench?" puts the red oil pressure light beside the service reminder; p. 11 "Just so you know" adds seatbelt and door-open lights; p. 19 was briefly a fill-in light log (later replaced).
- Page 3 now asks where roadside help comes from and whether the car has a spare, an inflator kit or neither; p. 15 points flat tires to the spare or inflator kit.
- All cross-references renumbered; the print file will need 5 folded sheets.

**Update · readability pass**
- Page 4: page references moved under each color's description so they no longer spill out of the cards.
- Cut the repeated "see p. 3" reminders; kept the three that matter in the moment (write your number down, roadside help when pulled over, which oil to add).
- Dropped the light log. Page 19 is now "What I can and can't do": the bear's two lists as stacked rows with check and x marks, easier to scan than side-by-side columns. Page 18 keeps the QR code and notes.

**Update · QR code and a link that never changes**
- Chose not to point the QR straight at the Claude link: a printed code can't change, but the address it opens can. Set up a free GitHub Pages address (jessboydd.github.io/bear-with-me) that forwards to the current Ask the Bear. When the standalone app exists, only the forwarding page changes; every printed booklet keeps working.
- Kept it in its own public repo, separate from the project repo, so the QR address stays simple and the app code lives on its own. (Note, Oct 31: the project repo is also public; Jessica chose to keep it that way for now.)
- Generated the QR, checked it scans to the right address, and placed it on p. 18 (with the address spelled out) and the back cover.
- Decided against sharing a Claude login with testers (against Claude's terms, and it would expose the whole account). Plan: build the standalone Ask the Bear before user testing so testers need no account.

**Update · first print proof**
- Made a home-printable proof: 3 letter sheets printed on both sides (flip on long edge), each cut in half to make 5 folded sheets that nest and staple into the 20-page booklet. Pages print at true size (3.5 × 5 in) with trim and fold marks; each sheet is labeled in the margin.
- Purpose: print, read on paper, mark up edits before a final print-shop file with bleed.
- Saved to `03-design/guidebook/Bear-With-Me-Booklet-Print-Proof.pdf`, with a spreads overview `booklet-spreads-v1.png`.

**Parked for later**
- After a minor crash: get safe, take photos, swap insurance info. Outside the lights-and-checks scope; could become its own card in the kit.
- Dead battery / jump start. Same scope question.
- Stick-on or die-cut tabs that stick out from the page (stick-on first, for user testing).

**Documentary moments**
- Cutting out the two size tests and trying them in the organizer and a dim car.
- Paging through the content doc with the verify flags visible: designing for safety, not just looks.

## 2026-10-25 · Ask the Bear leaves Claude

**Made**
- Moved Ask the Bear out of the Claude artifact into its own code in the `bear-with-me` repo, so testers won't need a Claude account (sharing a Claude login was ruled out).
- **Demo mode:** with no AI connected, the app gives sample answers. The camera, photo upload, chat, urgency chips, stop banner and light lookup can all be tried on a phone now.
- **Server piece for going live:** keeps the API key private, writes the bear's rules on the server so nobody can rewrite them from the browser, checks a tester code, limits photo size, and shrinks phone photos before sending.
- The chat avatar is now the simple bold bear from the booklet; Kit Bear stays as the brand mark. The stop banner now points to page 3 of the booklet for roadside help.

- **Update:** the app's light lookup now has all 14 booklet lights, grouped by color with the booklet's symbols.
- **Update:** added My car's numbers to the app, the booklet's page 3 on the phone. It's saved on the phone only. The bear uses the car, tire and oil numbers in its answers; phone numbers and insurance never leave the phone. A saved roadside number adds a Call button to the home screen and the red stop box.

- **Update:** brought the Claude version of Ask the Bear up to date from the new app's code (14 lights, My car's numbers, Call buttons, booklet bear). It still uses Claude's AI for the chat. Photos only work where Claude allows them, which is the reason the standalone app exists. Without Claude's AI, it falls back to demo answers.

**Decisions**
- Build first, accounts later: demo mode lets the screens be tested before paying for any AI.
- Host the live version on Vercel (free tier) when ready; GitHub Pages can't keep a key secret.
- A tester code plus a monthly spending limit protects against a public link running up a bill.

**Still to do**
- Merge the pull request and try the demo on a phone.
- When ready: Anthropic API account, Vercel account, then point the QR forwarding page at the live app.
- Verify the facts for the 8 newly added lights (brake, ABS, traction, airbag, low fuel, service reminder, seatbelt, door open) before testing.

**Documentary moments**
- Snapping a real tire photo in demo mode, then the same photo with the live AI.

---

## 2026-10-30 · Safety check against the RAV4 manual

**Made**
- Reviewed the booklet and app against the owner's manual for the test car, a 2017 Toyota RAV4 (warning lights pp. 78–82 and 615–634, overheating pp. 662–663, oil pp. 554–557, tires p. 675), plus photos of its door sticker, dashboard light check and dipstick.
- **Safety fixes:** the booklet was softer than Toyota in places. Battery/charging and ABS now say pull over and call for help; low tire pressure says stop somewhere safe soon; check engine and airbag say get it checked right away; overheating turns off the A/C first.
- **New:** power steering (red on the test car), and the triangle ! with screen messages, which is how this car shows oil pressure, overheating and charging problems.
- **US symbols:** the words BRAKE and ABS, and the engine with CHECK, matching the test car's dashboard.
- **Tires and oil:** a tip to read the number ending in PSI (the real sticker also shows kPa, French and the tire size); the spare can differ (60 vs. 33 on the test car); check monthly, including the spare; "within 1–2 PSI" became "at your number"; wait 5+ minutes for a warm oil check; add oil when below or near the low mark; dipstick marks drawn as dots.
- **Layout (Jessica's calls):** My car's numbers moved to page 2 and Start here to page 3; amber lights that still mean stop keep their color with a red STOP callout; power steering got its own half page; page 10 no longer repeats oil pressure; page 18's notes became a roadside phone line.
- **Size:** 4 × 5 in, with the extra half inch on the spine side for binding room. New print proof: `03-design/guidebook/Bear-With-Me-Booklet-Print-Proof-4x5-v2.pdf`.
- **App:** same changes, with a red STOP tag on amber lights that mean stop (pull request in `bear-with-me`). Content doc and its verification checklist updated: 17 facts confirmed from the manual, 5 still need a source.

**Decisions**
- Keep the booklet generic (not a RAV4 manual), and take the stricter advice wherever cars differ.
- Keep oil type generic, since not every tester drives a Toyota.

**Still to verify**
- Flashing check engine "treat like red"; oil color meanings; staying in the car vs. getting out on a busy road; what counts as "cold" tires; QR scan at printed size.

**Verification record (written Nov 22)**
- No record of the app side of this review was written at the time, so one was rebuilt from the `bear-with-me` repo history (pull request #3): each light's exact facts before Oct 30, after it, and now, with later changes listed separately. Saved as `05-documentary/session-records/Bear-With-Me-RAV4-Manual-Verification-Oct-30-2026.pdf`.
- Not recorded and still open: which manual page backs up each light, the manual's edition, and who checked what. Until those are filled in, this supports "reviewed against the RAV4 manual on Oct 30," not a page-by-page check.

**Documentary moments**
- Turning the key to ON in the RAV4 and photographing every light at once: the manual's system check, used as research.
- Finding that the booklet said "head somewhere safe" where Toyota says "stop immediately."

## 2026-11-01 · Orange cover, back cover tidy, live app link, one spread per page

**Made**
- Front cover changed from lavender to orange (bear's wave mark switched to cream so it still shows).
- Back cover: removed the roadside help fill-in line, so the QR code and "Ask the bear" now sit right under the 911 box. Page 18 keeps its roadside help phone line.
- New QR code on p. 18 and the back cover, pointing straight to the live app at https://bear-with-me-xi.vercel.app/app/. Scanned from the print file at 300 dpi to confirm it opens that address. The "won't scan?" address on p. 18 updated to match.
- New print proof with one spread per printed page (landscape letter, 10 pages, 5 sheets double-sided, flip on short edge): back + front cover, 2 | 19, 18 | 3, 4 | 17, 16 | 5, 6 | 15, 14 | 7, 8 | 13, 12 | 9, 10 | 11. Saved as `03-design/guidebook/Bear-With-Me-Booklet-Print-Proof-4x5-v3-spreads.pdf`.

**Decisions (Jessica) and why**
- QR points at the Vercel app directly instead of the GitHub Pages forwarding address. Trade-off: if the app's address ever changes, printed booklets would need new codes; the old forwarding address still works and also leads to the live app.
- One spread per sheet side makes the proof easier to print, trim and check page pairs.

**Learned**
- First double-sided print came out slightly off between front and back, which is normal for home printers (they often shift 1–2 mm). Added 1/8 in bleed: every page's color, the edge tabs and the cover checker pattern now run past the trim marks, so a small shift gets trimmed away instead of leaving white edges.
- Jessica checked her printer's shift: the back-side pages need to move 1 mm to the right to line up with the fronts. The back-side pages of the proof are now moved 1 mm right (this setting is for her printer; another printer may need a different nudge).
- Nov 8: Jessica printed the nudged proof. Front and back were still slightly off, so instead of more nudging she printed the sides separately and glued the backs together. A workable prototype method; a print shop proof with bleed would remove the issue.

---

## 2026-11-01 · Final usability test kit: safety check, photo recognition back, 16 pages

**Made**
- Checked both earlier kits (the original 7 sheets from Oct 21 and the 13-page Round 1 kit) against booklet 4 × 5 v2, page by page.
- Built the final kit on the Round 1 base: 16 letter pages, saved as `04-testing/test-kit/bear-with-me-test-kit-final.pdf`. Three versions in about 25 minutes (v1 14 pages, v2 new dipstick, v3 16 pages).
- Photo recognition back in the test on B1–B3: each card shows the light large on a dark dashboard square, redrawn from the app's own symbol code so it photographs cleanly. Participants can snap it, type it, or use the light list.
- New page 5, the bear's answer key: scores the bear apart from the person (right light from the photo, urgency matches the booklet, wrong or unsafe advice, retakes, fallback).
- New page 15, a tabletop tire sample: door sticker 35 PSI, tire wall "max 44 PSI" as a trap, gauge at 31 PSI. Right answer: needs air.
- New page 16, card X: an unscored blurred check engine photo with glare, to see whether the bear admits it can't tell.
- Score sheet, results summary, ready check, consent form and content map updated to match. Consent now says app photos go to an AI service.
- Build log for this session: Claude doc "Bear With Me · Final Test Kit Build Log" · [link](https://claude.ai/artifact/GmebRyRSQ18aMTCLLvPYBK).

**Safety fixes (sheets brought in line with the booklet)**
- Low tire light (B2): auto-fail for driving on a tire that looks flat, or blaming the cold without checking (p.8). The bear fails if it makes up a PSI number.
- High beams (B1): pass now includes switching off when following someone, not just for oncoming cars (p.11).
- Oil pressure (B3): "drive to a shop" added as an auto-fail (p.5, p.12).
- Facilitator rules: no adding or letting out air, no oil, keys out, hood shut, photograph the cards only.
- Page references: low tire is p.8, not p.7; booklet is 4 × 5, not 3.5 × 5; p.18 photo invitation stays visible now that photos are tested.

**Decisions (Jessica) and why**
- Asked for questions before building, rather than letting Claude guess the scope.
- Round 1 as the base; photo on B1–B3 only (the blurry B4 and puddle B5 cards left out); tire + optional oil for the A tasks.
- Live app build with an API key, so the bear's photo answers can be scored for real (demo mode gives sample answers).
- Asked for the sample dipstick to be less obviously low. It's now a realistic metal dipstick with the oil just above LOW; "it's between the marks, so it's fine" scores ½.
- Added the tabletop tire page and the unscored blurry-photo card X.
- Skipped a separate course/IRB check: participants were already recruited and will sign the consent form.

**Claude's calls (named so they could be undone)**
- Debrief card D2 now asks about trust in the bear's photo answers instead of what felt confusing.
- Ready check leaves booklet p.2 blank, so A1 tests finding the door sticker.
- Footer reads "Final kit", not "Round 2".

**Learned / still to do**
- Rendering and checking each page caught: a clipped "FULL" label, a facilitator note on a participant page that gave away the oil answer, rows too short to write in, and a blur on card X too heavy to read as any light.
- Nov 8: Jessica marked done in the build log the pilot photos of B1–B3 and X, color printing, and one app version on every score sheet.

**Documentary moments**
- "Ask me any questions you have before building": four quick choices set the whole scope.
- The dipstick: Claude made the answer unambiguous; Jessica pushed back that it was too obvious, so the final drawing tests whether people actually read it.


## 2026-11-09 · Sources added back to the final test kit

**Made**
- Answer key (p. 4 of `04-testing/test-kit/bear-with-me-test-kit-final.pdf`): new "Sources" box under the checked-against line. It keeps the owner's manual as the final word and links NHTSA's tire safety page (home of the TireWise campaign), the NHTSA TireWise safety flyer, and AAA's tire pressure monitoring research (Oct 2023). Links are clickable in the PDF.

**Decisions (Jessica) and why**
- Her Round 1 kit told facilitators to "verify guidance with car manual and credible sources" and named NHTSA TireWise and AAA, but the final kit had dropped the line and no links had been saved anywhere. She asked for it back, with links.

---

## 2026-11-22 · Self-tests, safety fixes and live retesting

Full log: `05-documentary/session-records/Bear-With-Me-Build-Log-Nov-22-2026.pdf` (Build Log Part 2, 16 pages: timeline, decisions, test runs, screenshots, and Jessica's prompts in order).

**Made**
- Jessica ran four self-tests on the live app (red oil-pressure light, low tire pressure light, high-beam indicator, blurry dashboard photo). Claude reviewed the code against her findings and proposed changes before touching anything.
- **Urgency:** stop label is now STOP SAFELY NOW; a new STOP & CHECK level for stopping to look (the tire light) as opposed to stopping to drive no further. A light's urgency only comes down when the driver reports a change and the bear agrees.
- **Safety backstop:** the app itself now spots emergencies in what the driver types (smoke, fuel smell, a crash, someone hurt, failing brakes) and tells 911 situations apart from stop-driving ones. It ignores negated, hypothetical, past, quoted and resolved statements ("I don't smell gas," "I was in an accident last year").
- **Tire advice:** measure all four with a gauge and compare to the door sticker or manual; roadside help when it isn't safe; no spare by default; a nearby pump may be fine after measuring, never promised.
- **Replies:** the reply limit was raised so answers no longer cut off; the bear knows what's on screen and doesn't repeat it; no blanket "don't touch your controls" while driving.
- **Testing:** free checks before every push, then live comparison runs (5 runs × 7 scenarios) of the old and new versions on a separate testing key. Final run: 0 of 70 replies cut off; all four findings fixed.
- Live in three steps: pull requests #12 (reply limit), #13 and #14 in `bear-with-me`.

**Decisions (Jessica) and why**
- Review first, no code changes until agreed, so every change was something she had approved.
- STOP SAFELY NOW over the booklet's STOP SOON, after checking how each stop light differs.
- Rejected Claude's first tire proposal to allow driving a few PSI low: advice must come from measuring and the car's own number.
- Left the printed booklet unchanged (her professor's advice); the app may be more cautious, and differences are flagged.
- A context-sensitive backstop, tested for false alarms as well as real emergencies.
- API key never in chat or the repo; a separate testing key, deleted afterward.
- Steady check engine light: Check soon, matching the booklet, over the bear's stricter choice.
- The log written only after implementation and retesting, without claiming a test with the full RAV4 manual.

**Learned / still to do**
- Live runs caught Claude's own mistakes, such as a round-2 rule that kept high beams on behind another car, and roadside wording that made replies too long.
- 20 of 70 replies ran a little over the word limit (minor).
- Jessica to retest the four self-tests by hand on the live app; the Claude version of Ask the Bear is behind the live app.

**Documentary moments**
- The red oil light screenshot before and after: "should I keep driving?" now gets STOP SAFELY NOW and the pull-over steps.
- Rejecting the "a few PSI low is fine" rule.
- Side-by-side run reports: the same seven scenarios, the old version against the new.

---

## Founder decisions (booklet and app)

Moments where Jessica made the call, collected Oct 25, 2026. Useful as documentary narration: what was decided, and what it shows.

**Designing for the real moment of use**
- **The insurance card:** page 3 asks which company and where the card is (kit, glove box or phone). In a stressful moment, knowing where something is matters as much as having it.
- **The no-signal question:** asking whether the app works on a back road with weak service made the printed booklet the no-signal backup, not just a companion to the app.
- **Ask the Bear's scope:** widened from dashboard lights to any car problem, because people don't arrive with tidy categories.

**Testing before committing**
- **Size:** tried 3 × 4 against 3.5 × 5 before deciding; chose 3.5 × 5 because it was easier to read.
- **The print proof:** printed the booklet to read and mark up on paper before any final file.
- **Her own phone:** testing the app herself caught two real bugs, the photo error and the missing Call buttons. Tracking down the photo error showed the Claude version had never asked for photo permission.

**Knowing when to push and when to stop**
- **The drawings:** "can still be visually improved," then an inspiration image, then "the bear does not need that much detail," then "that is good for now." Pushed for quality, then knew when more polish would hurt.
- **Tabs:** explored three styles and chose the labeled side tab. Paused tabs that stick out rather than adding cost and complexity now.

**Editing out, not just adding**
- **The readability pass:** dropped the short orange heading bars, cut the repeated "see p. 3" reminders, and removed the light log because it wasn't needed.
- **The can/can't lists:** moved into stacked rows so they're easier to scan.

**Controlling scope**
- **New content:** asked whether important lights were missing, added six, and parked the fender-bender and dead-battery pages for later: real needs, but outside this booklet's job.
- **Page count:** chose 20 pages over squeezing everything into 16 at a smaller text size, putting readability ahead of thinness.
- **Building order:** "build first, accounts later," testing the app in demo mode before paying for any AI.

**Changing course with new information**
- **Tester access:** planned to give testers her Claude login; on learning that breaks Claude's terms and would expose her account, switched to building the standalone app.
- **Her portfolio domain:** kept this project off it, separate from her personal brand.

**Checking against the real car**
- **The manual review:** used her own 2017 RAV4's manual and photos (door sticker, dashboard light check, dipstick) to test the booklet, then chose to keep it generic while adopting the stricter "stop" advice.
- **Spine room:** widened the booklet to 4 × 5 in after printing, putting the extra half inch at the staples.

**Consistency across the product**
- **Matching the booklet:** asked for the app to have the same 14 lights and the same "My car's numbers" as the booklet, and the same bear on the home screen as in the chat. The booklet and the app now read as one system.

---

## Template for the next entry

**Date · title**

**Made**
-

**Decisions and why**
-

**Learned / still to do**
-

**Documentary moments**
-
