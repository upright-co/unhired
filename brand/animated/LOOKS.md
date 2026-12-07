# Animated infographics: looks

Every daily animated infographic (1080x1350, 4:5, seamless loop, rendered with
`scripts/render-animation.mjs`) must look clearly different from the last 7 in the log
below, while staying on brand.

## Always on brand (never change)
- Fonts: Sora (headlines), DM Sans (body), JetBrains Mono (labels, numbers, tags).
- Colours: ink #09070F, coral #F65663 / #FF8A94, violet #9452F2 / #B07CFF, white, mist #F4F2F8.
  Accents come only from coral and violet; any other colour is a tint of these.
- Unhired logo once, small and quiet so the video never reads as an ad: `height:24px; opacity:.7`
  in a corner (`../facebook/logo-ondark.png` on dark, the dark logo on light). Never bigger, never
  centred, never animated (Brandon, 2026-11-19).
- Wording follows content/WRITING.md: plain, specific, no selling, no pricing, no guarantee, no place names.
- render(t) is a pure function of time; the loop is seamless (last frame flows into the first).

## What must change from one to the next
Pick a different combination each day. Don't repeat the same **layout** within 7 days, and
don't use the same **background** two days in a row.

- **Layout / story shape**: card grid team · day timeline / clock · flow chart with moving
  tokens · before/after split screen · big-number counter with bar race · stacked checklist
  that ticks off · inbox/queue that empties · map of hand-offs (AI ↔ person) · donut/ring
  breakdown · step ladder / staircase · chat transcript · calendar week filling in.
- **Background**: ink dark with grid · flat mist light · solid coral · solid violet ·
  ink with a big coral/violet duotone shape · light paper with ink lines.
- **Motion style**: pop-in cards · draw-on lines · counting numbers · sliding conveyor ·
  typewriter text · camera pan across a wide canvas · pulsing nodes.
- **Type treatment**: huge headline top · headline on the left with content right ·
  big mono number as the hero · headline at the bottom.

## Log (newest first)
| Date | Slug | Layout | Background | Motion | Type |
|---|---|---|---|---|---|
| 2026-12-07 | ai-employee-contract | chat transcript as a provider Q&A (ink chat panel, 5 coral "you" questions, mist "a good answer" bubbles with a violet IN WRITING stamp; thread scrolls as it fills), white tracker card below with a 0/5 mono counter and 5 dashed pills (scope, no training, ownership, mistakes, the way out) filling ink | light paper with ink lines and a coral margin rule, ink chat panel | pop-in bubbles + typewriter answers + stamp landing + pills filling + counting tracker + scrolling thread + typing indicator | huge headline top, second line in gradient |
| 2026-12-06 | introducing-ai-to-employees | before/after split screen as "instead of / say" (4 rows: ink cards with the vague announcement line, mist cards with the specific line and a violet label: the duties, what changes for you, the job question, who manages it), ink banner typing the five things every announcement covers | solid coral with a soft violet corner shade, ink and mist cards | pop-in ink cards + coral strike-through drawing across both lines + mist cards sliding in + typewriter specific lines + pulsing violet ring on the active card + typed banner | huge headline top, second line in white |
| 2026-12-05 | ai-employee-tools | map of hand-offs as an access map (ink AI Receptionist hub in the centre, six white system cards in two columns: email, booking calendar, patient records, texts, billing, admin settings; each gets an access-level pill: ink "acts alone", violet "draft for approval", coral "read only", dashed struck-through "no access"), four-box tally counting the levels, typed closing line | flat mist light with white cards and an ink hub | draw-on gradient curves with a coral token + dashed ghost cards popping into white cards + pills popping in + counting tally + pulsing hub ring + typewriter closing line | huge headline top, second line in gradient |
| 2026-12-04 | ai-for-consulting-firms | card grid filling in as a tracker board (a 23-item client data request list in a 4-column grid under a Mon-Fri day strip; dashed "requested" tiles turn into checked ink tiles, one coral "scanned PDF, asked again" tile fixed next day, one violet "NDA first, to partner" tile, one coral dashed "follow-up Monday"), mist stats panel counting received / sent back / with a partner | ink with a big coral/violet duotone circle split on the diagonal (top right) and a faint violet outline ring bottom left | pop-in tiles + day strip filling left to right + typewriter daily log line + counting stats + pulsing active day | huge headline top, second line in ink on a white pill |
| 2026-12-03 | ai-for-logistics-companies | flow chart with moving tokens, drawn as a winding route (one load travels 4 rows through 8 stops: order in, appointment, picked up, in transit, running late, delivered, damage noted, invoice; ink cards for the AI Employee, two mist cards with a coral tag for a person) with a split ink/mist tally counting 6 and 2 | solid violet with ink and mist cards, ink road with a white dashed centre line | coral truck token travelling a draw-on road + pop-in cards replacing dashed placeholders + typewriter details + counting tally + pulsing nodes | headline at the bottom (second line in ink) beside the tally |
| 2026-12-02 | ai-for-nonprofits | stacked checklist that ticks off (5 receipt rules checked against 4 example gifts: $40 online, $300 cheque, $150 gala ticket, $5,000 first gift) beside a mist paper donation receipt with a zigzag edge that writes itself, coral "written acknowledgment" / "disclosure" blocks, a violet note for staff and a SENT stamp | ink dark with grid and faint coral/violet glows, light paper receipt as the one bright object | typewriter receipt lines + draw-on ticks with pop + counting gift amount + receipt sliding in and lifting away + stamp landing | big mono number as the hero (gift amount), smaller headline top left |
| 2026-11-30 | ai-collections | day timeline / clock reworked as one account's 90-day history (8 events from statement to closed, two violet "a person" cards for the plan decision) beside an ink balance card counting $2,400 to $0, promises kept/missed and a written plan policy | solid coral with ink cards and a soft violet corner shade | camera pan down the timeline + typewriter details + counting balance and progress bar + pulsing active node | headline on the left with content right |
| 2026-11-29 | ai-answering-service | step ladder / staircase (incoming 11:15 pm call card on top, 5 escalation steps climbing bottom-left to top-right: screen, emergency instructions, page on-call "no answer", page again "answered", tell and log) | light paper with ink lines and a coral margin rule, ink call card | typewriter caller quote and step details + draw-on staircase line + coral token climbing + counting clock | headline at the bottom |
| 2026-11-28 | ai-accounts-payable | inbox/queue that empties (6 bills slide off a payables conveyor into a check card, 4 checks each, then drop into "Thursday payment batch" or "Held for a person"; end card "inbox cleared") | ink with a big coral/violet duotone circle (bottom right) and an outline ring | sliding conveyor + pop-in check stamps + arcing tokens into bins + counting batch total | huge headline top |
| 2026-11-27 | ai-receptionist-for-veterinary-clinic | before/after split screen used as a sorter (8 vet clinic calls typed into an incoming box, each flies into "AI Receptionist handles" or "Goes to a person", live counts, closing line in the box) | flat mist light with coral and violet tinted columns, white cards | typewriter caller quotes + cards flying and shrinking into columns + counting totals | headline at the bottom |
| 2026-11-26 | ai-for-marketing-agencies | map of hand-offs (AI Employee hub in the middle, five agency role cards around it, each showing what it prepares and what the person decides) | solid violet with ink cards and an ink hub | typewriter "prepares" line + coral token travelling on draw-on lines + pop-in "decides" line + rotating dashed ring | huge headline top (second line in ink) |
| 2026-11-25 | ai-employee-roi | donut/ring breakdown (receptionist seat cost, 60% coral share, violet manager-time slice, break-even in the centre, legend rows below) | ink dark with grid (no glows) | draw-on arcs + counting centre number + typewriter final line + pulsing ring | headline at the bottom |
| 2026-11-24 | managing-ai-employees | big-number counter with bar race (manager's hours per week for weeks 1-12, three phases, phase card below) | ink with a big coral/violet duotone diagonal band | counting numbers + bars growing in sequence + pulsing active bar + cross-fading phase card | big mono number as the hero |
| 2026-11-23 | ai-employee-mistakes | flow chart with moving tokens (4 mistakes drop down a rail, each caught by a different layer, then a "fix the cause" banner) | flat mist light with white cards and ink catch slots | typewriter action line + falling dot on a draw-on rail + pop-in caught cards + pulsing nodes | huge headline top |
| 2026-11-22 | ai-patient-intake | chat transcript in a phone (patient and AI assistant, Thursday to Monday, two hand-offs to a person) beside a file-completeness meter | solid coral with ink cards | typewriter bubbles + scrolling thread + counting percent | headline on the left with content right |
| 2026-11-21 | ai-order-processing | stacked checklist that ticks off (6 checks, 3 orders: one passes, one asks the buyer, one goes to a person) | solid violet with ink cards | order ticket sliding in + draw-on ticks + pulsing active row | headline at the bottom |
| 2026-11-20 | ai-marketing-assistant | calendar week filling in (days as rows, 10 tasks, AI Employee vs manager cards, running totals) | light paper with ink lines and a coral margin rule | draw-on ruled lines + pop-in cards + counting totals | huge headline top |
| 2026-11-19 | ai-accounts-receivable | step ladder climbing bottom-left to top-right (5 reminders, last one to a person) | ink with a big coral/violet duotone circle | counting day number + cards sliding in with draw-on risers | big mono number as the hero |
| 2026-11-18 | ai-office-manager | inbox/queue that empties into two bins (AI Employee vs person) | flat mist light | sliding conveyor + cards morphing into rows | headline at the bottom |
| 2026-11-14 | ai-receptionist-day | day timeline / clock | ink dark with glows | typewriter + pop-in | huge headline top |
| 2026-11-14 | ai-employee-team | card grid team around a core ring | ink dark with grid | pop-in cards + pulsing ring | huge headline top |
