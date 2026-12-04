# Rotapp changelog

Newest first. One entry per version; older files are not kept, so this is the record of what changed.

## 0.9.6 — 3 Dec 2026
- Changing "This is me" now switches rotas. A pop-up asks first ("Switch to …? Your rota will change to theirs."); on Switch, that person's shifts become yours and yours go back on the team list.
  - Your own bits (leave notes and requested marks, office days, allowance and C-day adjustments) are kept under your name while switched and come back if you switch back. The new person starts with none.
- No name is built in any more. On a new phone the first rota import asks "Which one is you?" and lists everyone in the file by office; tap a name and Rotapp reads that row.
- Phones where "This is me" was changed on an earlier version (so they showed the wrong person's shifts) put themselves right when they open 0.9.6.
- Backups now include the kept bits.

## 0.9.5 — 16 Nov 2026
- Code tidy-up only: nothing looks or works differently.
  - Removed code left behind by earlier versions: the old booked-leave sheet (replaced by the booking view in 0.9.3), an unused helper, two unused tap/tick handlers and an unused import.
  - Removed 33 style rules for parts of the screen that no longer exist (old settings cards, tick boxes, chips and note styles).
  - Small efficiency gains on the Leave screens: today's date and each booking's note are worked out once instead of once per day or twice per card.
  - Comments and section order tidied (animation settings now sit in their own section; duplicate comments removed).
- Fixed a hidden error: moving to Leave or Settings while a week or month was still sliding logged an error behind the scenes (nothing visible went wrong).
- Checked by running the same 2,000 or so taps through 0.9.4 and 0.9.5 side by side on phone and desktop sizes, light and dark, and comparing every screen, style and saved value.

## 0.9.4 — 14 Nov 2026
- A booking's note is now its title: booking cards show the note instead of the leave type, and the booking view shows the note as its heading with the dates underneath.
- Carried-over days are no longer worked out for next year: you type them in (0 until you do), the same as this year.

## 0.9.3 — 14 Nov 2026
- Leave tab reworked:
  - Counts as tiles: a big Holiday tile (left of your allowance, used, requested) that you tap to add leave; smaller tiles for holiday booked, C days left (tap for the bank holidays list) and sick days. An "Other leave" line appears only when your rota has Other days. The Add leave button is gone.
  - Booked leave as slim coloured cards. Tapping one opens a view of the booking: dates, type, days counted, note, the month(s) with all your shifts, and (optional) who else is off. "Edit" in the top right changes it; Delete is only in edit mode, asks first, and has Undo on the toast.
  - Year menu: last year (read-only), this year and next year. Next year can be fully edited; its carried-over days are worked out from what's left this year (approved holiday only) unless you type your own.
- Add / Change leave: Requested or Approved under the type (not for Sick; slides away behind it), a note, a calendar of your shifts where you tap the first and last day, date boxes under it, and the day count under the Add leave button.
- Requested leave is shown striped, faded or outlined (your choice) on the Leave tab, Month and Week, and becomes approved by itself when an imported rota shows it.
- Importing a rota: your leave that the rota shows is kept (with its note); leave it doesn't show is removed, and a pop-up lists it.
- Settings › Leave: allowance and carried over side by side with the total, for the year shown on the Leave tab; no carry-over limit; switches for C days, Sick days and Other leave, "Show who else is off", and the requested-leave look.
- Undo of an edit or swap now puts a day back exactly as it was, including blank days. Deleting or shortening leave restores what was there before.

## 0.9.2 — 13 Nov 2026
- Who's on: shift cards always appear in shift order (M, L, E). Your own shift's card still starts open, wherever it sits.

## 0.9.1 — 10 Nov 2026
- Alarms removed for now (Settings › Alarms, the day editor's Alarms dropdown, the update confirmations and the setup guide). The idea is parked and may come back.
- Office days stay: the Office pill in the day editor on weekday M shifts.
- Data saved by 0.9 still loads; its alarm settings are ignored.

## 0.9 — 10 Nov 2026
- Office days: an Office pill at the top right of the day editor on weekday M shifts. Every M starts as a home day; office days are only ever set by hand.
- Alarms (optional, off until you turn on "Use alarms" in Settings › Alarms):
  - Alarms per shift type, only for the types in your rota (no Off, leave, sick or PH); M office has its own list. Each type and each alarm has its own switch.
  - Tap an alarm to edit it in a pop-up with scroll wheels: a fixed time (the default) or a time before the shift starts.
  - Day editor: a slim Alarms dropdown above Who's on, closed to start. Changes there affect that day only, with Reset; changed days keep their own alarms.
  - Update alarms hands the rest of this week plus next week to the "Rotapp save" shortcut. An evening Shortcuts automation ("Rotapp alarms") sets the alarms due in the next 24 hours and warns when the schedule is about to run out.
  - "Update alarms automatically" (off to start) with "Confirm with": Pop-up, Banner or Warning. An out-of-date hint and the Update alarms button always show.
  - "Set up on iPhone": step-by-step guide to build both shortcuts and the automation.
- Saved data moves to version 3 (office days and per-day alarms); older data upgrades automatically and backups include the new parts.

## 0.8.7 — 27 Oct 2026
- No page bounce: screens that fit on one screen no longer drag up and down. Long screens (such as Settings with cards open) still scroll and keep the bounce at their ends.
- Changes happen on tap: sliding controls (Add leave type, Week view, Style, Theme, Speed, Ease) and animation switches update the screen straight away with a quick fade, while the highlight or knob is still sliding (was after it landed).
- The same quick fade when the screen changes after: Done in the day editor, confirming a swap, undoing a change or swap, choosing whose rota to show, saving or deleting leave, and removing a person.

## 0.8.6 — 27 Oct 2026
- Add leave: the Type control's sliding highlight now fades into the type's colour (Holiday yellow, Sick pink, C tan), with the label in that type's text colour.
- No zooming: pinch, double-tap and the automatic zoom when tapping a field are all off (fields now use 16 px text).
- "Show rota for" picker opens to the same height as the day editor, just under the month/week title.
- ↺ (jump to today) fades out the moment it's tapped, and appears or disappears as soon as the target month or week is known on swipes and arrow taps, instead of after the slide.

## 0.8.5 — 27 Oct 2026
- Bug sweep (phone at 320 and 390 px, light and dark, desktop): fresh install, PDF and xlsx import, every tab, every Settings card and row, day editor, swap steps, leave sheets, Add leave, viewing and removing people, backup round-trip, Escape, rapid month swipes. No sideways overflow anywhere.
- Fixed: on desktop, if the window was narrowed to phone width while the day editor was open in the side panel, the panel vanished but swiping stayed blocked.

## 0.8.4 — 27 Oct 2026
- Switches slide like iOS switches: the knob moves first and the screen updates once it lands (follows the Toggle highlight setting and Speed).
- Fixed: a brand-new install (no saved data yet) failed to open in 0.8.3.

## 0.8.3 — 27 Oct 2026
- Animation settings in Settings → Appearance, under an "Animations" heading: an Animations switch; Speed (Relaxed / Normal / Quick, for everything except swipes); Fine-tune swipes (swipe length 450–900 ms and ease: Standard / Soft / Extra soft); Per area switches (Swipes, Sheets, Pop-ups, Add leave slide, Settings cards, Toasts, Toggle highlight); and Follow iPhone Reduce Motion (on by default; when the iPhone has Reduce Motion on, animations are off and a note explains how to override it). The Appearance summary shows the animation state.
- Month shift counter updates as soon as the new month is known (when you let go, or tap an arrow or ↺), with a quick fade, instead of waiting for the slide to finish.
- ↺ (jump to today) shows from one month or week away (was two).

## 0.8.2 — 26 Oct 2026
- Add leave and Change leave no longer scroll sideways on iPhone.
- MA grouped with M, and LA with L. They keep their own codes and colours, but MA has M's hours and LA has L's, so times show on Week cards, in the day editor and in Who's on. Who's on has one section per group (M with MA, L with LA, then E); each person keeps their own tag, and your group comes first and open. MA and LA only ever swap with each other: blocked people show "Not swappable" in step 1, blocked days are disabled in step 2, and Confirm checks again.

## 0.8.1 — 26 Oct 2026
- Day editor (and its swap steps) expands up to just under the month or week title. Other sheets still go to ¾ of the screen.
- Undo on the day editor's edit line: "Undo swap" puts both of you back to your original shifts on every day in that swap; "Undo" on a hand edit puts the day back to its original shift. Both ask to confirm first.

## 0.8 — 26 Oct 2026
Built from the UI chat's build notes (build-notes-animations.md and build-notes-ui.md). Every animation now moves only with transform and opacity, so it can run at the iPhone's full 120 Hz.
- Day editor sheet: slides up with the iOS sheet curve (450 ms) and the dim fades with it. It opens at normal height; swipe up for ¾ of the screen, where the editor stays fixed and only Who's on scrolls (a thin divider shows once it has scrolled). Drag down to shrink, flick down, tap the dim, Cancel or Done to close. Cancel and Done sit on their own pinned bar. The sheet can be caught mid-slide. Replaces the 0.7.6 "below the fold" layout. Desktop keeps the side panel.
- The same sheet is used for the person picker (tapping search expands it), Bank holidays worked and Booked leave (normal height only).
- Swap steps slide in from the right inside the sheet like iOS navigation; step 1 expands the sheet; the bottom bar's buttons change per step with a fade. Choosing a day moves the outline instantly.
- Import pop-ups (and the Remove confirmation) fade in with a slight scale-up; each next step dips out and back in; closing fades out.
- Add leave and Change leave slide in over the Leave tab, which slides 30% left under a soft shade. Change dates closes the booked-leave sheet and opens Change leave together.
- Segmented controls (Week view, Day style, Theme, Add leave type) have one sliding highlight; the screen updates when it lands. Add leave type is now a segmented control.
- Toasts drop in from the top and fade away.
- Settings cards and the rows inside them (Groups in the swap list, Who's on and its offices, People) open with transform-only slides; Who's on sections in the day editor too. Tab switching stays instant.
- Swap markers: swapped days get a corner triangle on Month and Week in the colour of the shift they replaced (Off: black in dark mode, white in light), on other people's rotas too.
- Edit notes: each changed day keeps a small note (what it was, swap or edit, and with whom). The day editor shows a line under the date, e.g. "M → L (edited by you)" or "(swapped with Brooke)". Leave clears notes on its days; re-importing a month clears that month's notes; backups include the notes.
- Reduced motion: everything jumps straight to the end state.

## 0.7.6 — 26 Oct 2026
- Person chip under the Week and Month titles: "Me ▾", or the person's name with "view only" and a ✕ to go back to you. Tap it to open a sheet with search, "Back to me" at the top and everyone grouped by office.
- Settings → Rota → Showing has a "Me" button to the left of the dropdown (greyed out while you're showing yourself).
- Day editor: "Who's on" sits below the swap button, revealed by scrolling. Everyone working that day, grouped by shift (yours first and open, the rest collapsed) and then by office, with each shift's time and head count. When you're off, every shift starts collapsed. Cancel and Done stay pinned at the bottom. On desktop the list shows straight away in the side panel.
- Settings → Rota: new "Who's on" row to choose offices, and people within them, for that list. Everyone is shown to start with; new people show if their office is ticked; unticking only hides them from the list.
- "Groups in the swap list" is now a summary row that opens in place, like People.

## 0.7.5 — 25 Oct 2026
- People list moved into the Rota card: a "People · N people" row at the bottom of the card opens the list in place (closed by default). The separate People card is gone.

## 0.7 — 25 Oct 2026
- C days: 1 C day earned for each English bank holiday worked on M, L, MA, LA or E, counted automatically. Leave tab has a C block (left of earned) and a "Bank holidays worked" sheet with a +/− adjust. Unused C days reset each January.
- Add leave has a C option (works like Sick; warns if C would go below zero, still lets you save).
- Day editor: Holiday is greyed out on Saturdays and Sundays; warns when a single day takes Holiday over the allowance or C below zero (still lets you save). Shows the shift time in the header.
- Week cards show the shift time under the letter (M 08:00–16:30, L 15:00–23:30, E 23:00–07:30).
- New year carry-over is worked out from last year's unused Holiday, capped at 2 (still editable).
- People list: everyone ever imported stays; a People card in Settings (closed by default, summary only) lets you remove anyone (their shifts are deleted until reimported); names missing from the latest import show "last seen".
- Import preview has a People section (closed by default) to skip people or whole offices; skipped and removed people start unticked next time; skipping leaves their existing shifts alone.
- Settings cards open and close with a smooth slide and fade; the version line sits at the bottom of Settings.

## 0.6 — 25 Oct 2026
- UI v2.0: Dark-first look, with a light version (mirror of dark); Auto follows the phone. New shift colours and a ring on today.
- New app icon: shift stripes (green, blue, yellow on dark).
- Leave tab redesigned: tap the year to switch to the previous year (read-only, no Add leave) and back; "Counting from October" note when a year starts part-way; C and Sick counts can be hidden; Other shows only if used that year.
- Allowance is now kept per year. Settings has a new Leave card (after Appearance) for this year's allowance and carry-over, and which counts show on the Leave tab. A new year copies last year's allowance; carry-over starts at 0.
- The temporary allowance fields at the bottom of the Leave tab are gone.

## 0.5 — 25 Oct 2026
- Import now stores everyone's rows, grouped by office as in the rota (people not in the most recent import drop off the list).
- Import preview has a "Showing" picker to check any person's months.
- Settings → Rota → "Showing" switches Week and Month to another person, shown with a grey "· view only" pill; their days can't be edited.
- Swap shifts from the day editor: pick the person (London and Dubai by default, set by tick boxes in Settings), then their day (current month, next month behind "Show"), check, confirm. Both people exchange shifts on each day involved. Only this month and next can be swapped.
- Settings redesigned as cards: blue Import card at the top with Backup behind its arrow, then Rota (Showing, swap groups, Week view, This is me) and Appearance. One card open at a time.
- Holiday allowance and carry-over moved to the bottom of the Leave tab (stopgap until the Leave redesign).
- Backups include everyone's rows.

## 0.4 — 24 Oct 2026
- New swipe: only the days or week cards slide; header, weekday letters and summary stay still.
- 900 ms snap with a soft ease-out; fast repeated swipes and arrow taps always register, even mid-slide.
- Month title rolls like a slot machine as you drag.
- Month frame is always 6 rows, with shorter months centred.

## 0.3 — 24 Oct 2026
- Plain ↺ between the left chevron and the title jumps back to today; shows from two months or weeks away. Replaces the Today pill.

## 0.2 — 24 Oct 2026
- Swipe between weeks and months, following your finger; arrows kept.
- App opens on the current month.
- "Today" pill beside the title when away from today.

## 0.1 — 24 Oct 2026
- First working prototype: Week, Month, Leave and Settings.
- Import from PDF or xlsx with preview, warnings and "already has data, replace it?".
- Day editing, Add leave, backup export and import, offline use, light and dark themes.
