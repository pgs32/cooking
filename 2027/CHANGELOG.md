# 2027 – changelog

## 2026-12-30.2
- Merge-only files correct the interest on a maturing account that is already there (same bank, person, amount and date) instead of adding it a second time; the received tick and your own notes are kept

## 2026-12-30.1
- Schedule: categories on every entry, chosen automatically from the name and editable, including your own; shown in the list and the CSV export
- Schedule: search by name, category, month, amount or notes; filter by category, payment method and paid or still to pay; totals follow what is found
- Schedule: sort by month, category (with a total for each), payment method, cost or name
- Merge-only files skip schedule entries with the same date and amount as one already there, and open the schedule afterwards

## 2026-12-29.8
- Merge-only files can set the payment method on schedule entries that have none; choices already made are kept

## 2026-12-29.7
- Schedule: Payment drop-down on each entry (Direct Debit or Tesco MasterCard), shown in the list and the CSV export; the last choice is remembered for the next new entry

## 2026-12-29.6
- Schedule: maturing accounts, with bank, maturity date, value including interest, interest and whether it is an ISA; shown in the month they mature, kept out of the bills totals, with their own filter, received tick and CSV export
- Restore accepts merge-only files, which add entries and cannot replace what is there

## 2026-12-29.5
- Schedule: last year's prices now have an estimated increase added (5%, editable in the banner, 0 for none), labelled as an estimate on every entry with the original price; the CSV export has both amounts

## 2026-12-29.4
- Schedule: the three totals at the top are in whole pounds so they fit on a phone

## 2026-12-29.3
- Schedule: "This is last year's price" tick box; marked entries show a "2026 price" badge, totals that include them show ≈, and a banner counts them and can list only those
- Changing the amount clears the mark; the choice is remembered for the next new entry; added to the CSV export

## 2026-12-29.2
- New Schedule tab: items, bills and subscriptions listed by month with monthly and yearly totals; one-off, weekly, 4-weekly, monthly, 3-monthly, 6-monthly or yearly; tick when paid; filter by type; CSV export and included in backups
- The Audible renewal is already in May
- The tab bar now scrolls sideways, as there are 11 tabs

## 2026-12-29.1
- Books: Audible account card – expiry date, credits left, credits needed at one a month up to the expiry month, and any shortfall
- "Use a credit" records the date and audiobook and takes one off (with Undo); Edit changes credits, expiry, renewal cost and notes; included in backups

## 2026-12-28.1
- Books: audiobook listening time is now two boxes, hours : minutes, because phone number pads have no ":" key
- Books: "One book a month" bar at the top – green on target, red when behind, with a marker for how many are due by now (each month's book is due by the end of that month; books, eBooks and audiobooks all count)
- New Alcohol tab: the 14 units a week guideline and average units for a pint of beer (2.3) and a large glass of wine (3); journal of date, wine or beer, and units (left blank, the averages are used), totalled Monday to Sunday and shown green within the limit or red over it; bar graph by week with the limit line; weekly and monthly averages; CSV export and included in backups

## 2026-12-19.2
- Books tab: choosing Audiobook (wish list or read list) shows a Listening time box in hh:mm; shown on each audiobook, total listening time under the Audiobooks count, and in both CSV exports

## 2026-12-19.1
- Books tab: new Library return date on both the wish list and the read list – blank by default, with a date picker and Clear button
- Borrowed titles show a badge: green while there's time, amber when 5 days or fewer are left (and on the day), red with the number of days once overdue; included in both CSV exports

## 2026-12-18.2
- New Goals tab: goal, whose (Simon, Helen or both), category, priority, status (not started, on track, behind, done, dropped), target date, optional measure (so far / target / unit) or a checklist of steps, why it matters and notes
- Progress bars, overdue target dates highlighted, filter by person and status, sort by category, priority, date or progress; included in backup/restore and its own CSV export

## 2026-12-18.1
- Books tab: new wish list above the read/listened-to list, with title, author, priority, cost and format (Book, eBook or Audiobook); sorted by priority with a running total cost and format filter
- "Finished it" moves a wish-list title straight onto the read list (pick month, rating and review); eBook added as a format; wish list in backup/restore and its own CSV export

## 2026-12-15.4
- New Weight tab for Simon and Helen: date, who, weight (kg or stones & pounds) with BMI worked out from each person's height
- Line graph at the top with buttons for Simon/Helen weight and BMI and time range (1 month to all), healthy BMI band and tap-to-read values
- Latest weight, BMI band and 30-day / since-start change for each person; list with filter, sort and change since previous weigh-in; CSV export; included in backup

## 2026-12-15.3
- Tags on every home, finance and holiday plan (comma separated, tap existing tags to reuse) alongside the category
- Lists can be filtered by category and tag (plus status and priority), searched including #tags, and sorted by tag or category with group headings; "Clear filters" button
- Tapping a tag on a plan shows everything with that tag; tags included in CSV and shared text

## 2026-12-15.2
- New Books tab: month, book or audiobook, title, author, star rating and review; grouped by month with totals, filter, search, sort and CSV export; included in backup/restore

## 2026-12-15.1
- First release: home improvement projects, financial objectives and holidays with priority, status, category, dates, cost estimate (or cost breakdown), amount spent/achieved, steps/milestones and notes
- Overview: counts, estimated spending by type and month, budget check, savings progress, coming up in the next 60 days, high priorities
- Timeline: Gantt-style year view with steps, unscheduled list, month-by-month list, share the year's plan
- Search, filter (status, priority) and sort on each list; backup/restore, CSV and text export; installable PWA, works offline
