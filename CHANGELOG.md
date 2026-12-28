# Changelog

## 2026-12-28.2
- History → Items bought: new 📊 Spend by category and 🏪 Spend by shop buttons – each shows a bar graph and a pie chart with £ and % for this month, 3 months, 12 months or all purchases; tap a bar or slice to pick it out. The pie shows the seven biggest, with the rest grouped together

## 2026-12-28.1
- Shop timer: starts when the first item goes in the basket and stops when checkout is completed; shown in the basket bar and on the checkout screen, where the minutes can be changed (0 = leave it out). Over 6 hours is treated as a forgotten checkout and not recorded
- Journal: each shop shows items bought, total time and time per item, with a bar graph for each across the last 12 / 26 / 52 shops (tap a bar for the details); new sorts Longest time and Slowest per item; times are in the CSV export
- History → Items bought: arranged under category headings, with By category / By frequency buttons, a category filter and "Bought N times" on every item (also in the CSV export)
- Adding an item: if it matches, or partly matches, something in History, a box asks "This item was found in history – do you want to add it?" Yes adds it with its last quantity, price and category; No goes back to what you typed, and Add then adds it as a new item

## 2026-12-21.1
- Shopping → 🍷 Wine: a wine list with date, shop, red / white (also rosé, sparkling), wine, vineyard, type, country, year, wine of the week price and normal price, plus notes; shows the saving when bought as wine of the week
- 🕘 From history: pick any wine you've bought and checked out – date, shop and price per bottle are filled in, with type, colour and country guessed from the name (and vineyard/type/country/year copied from the last time you listed the same wine). ⇄ swaps the price into the wine of the week box
- History → Items bought: 🍷 button on wine purchases adds them to the wine list (lit up once added; tap again to edit)
- Search, red/white filter, sort (date, name, colour, country, vineyard, type, year, price, biggest saving, shop), CSV export; wine list is included in backups and merged on restore

## 2026-12-19.1
- History → Items bought: ✎ on each purchase opens an edit form – item, comments, date, quantity, unit price, shop, category, tag – with Delete. Item, quantity, price, category, tag and comments are kept in step with the Journal shop (its totals are recalculated)
- Recurring items: tap 🔁 on an item in History to mark it as bought every week (shown as "🔁 Recurring · Aldi"); a 🔁 Recurring chip filters History to just those items. The edit form also has the Recurring tick box and the shop to use for it
- Shopping list: new 🔁 Recurring button – lists every recurring item (latest quantity, price and category from History), all ticked, with the shop set to Aldi by default (change it for this shop, or keep each item's own shop); then start a new list or add to the current one. Items already on the list aren't added twice
- Recurring items are included in backups and merged on restore

## 2026-12-17.3
- Unit pricing: the item form asks for the unit price; the line price is quantity × unit price (shown under the line price on the list, e.g. "2 × £0.99"). Existing items keep their line price, shown as a unit price. "÷ quantity" turns a known line total (e.g. a weighed item) into a unit price
- Keypad: tapping the unit price opens the app's own keypad instead of the phone keyboard – digits, . + − × ÷ ( ) % ⌫ C – with the result and line total shown as you type
- Shopping list filter: All / In basket / Outstanding
- Finished sections: when every item in a section is in the basket or marked unavailable, the section is shaded pale red with a ✓
- Inventory: 📅 Use-by calendar – month view of use-by dates coloured green/amber/red, previous/next month, tap a day to see (and open) its items; follows the location filter and search

## 2026-12-17.2
- Calculator: 🧮 button next to "Price for line" in the item form – keypad with + − × ÷ and brackets, a "× quantity" button (e.g. 0.25 × 3 bananas) and "Use £x.xx" to fill the price
- Basket items can be edited from the checkout screen: each line shows its price, and tapping it (or ✎) opens the item form; saving or deleting takes you back to checkout with the totals updated

## 2026-12-17.1
- Use-by prompt: ticking a perishable item into the basket (meat & fish, dairy, cheese, eggs, bread/bakery, cakes, pastry, savoury, frozen, fruit & veg, biscuits) asks for a use-by date, with quick buttons (Today … +2 weeks; +1 month … +1 year for frozen) and "Same as last time"; Skip or leave blank to carry on. Not asked for drink, beer, wine, tinned products, crisps/snacks, store-cupboard or non-food items
- The date shows on the item while it's in the basket and can be changed in the item form; at checkout it goes into the inventory with the item (the earlier date is kept if it joins an existing item) but not into History or the journal
- "Don't ask again" for a single item; Data → Settings can turn the prompt off or re-enable items
- Use-by colours: green more than 2 days away, amber within 2 days, red on the use-by date or after; "use soon" warnings now cover the next 2 days

## 2026-12-16.8
- Import recipe page shows a reminder at the top: "On a recipe page, tap the address bar, type Save to Cooking and tap the bookmark in the suggestions", with a link to set up the bookmark

## 2026-12-16.7
- Unavailable items: tap 🚫 on a list item (or tick "Unavailable" in the item form) to move it to a new 🚫 Unavailable list, noting which shop didn't have it and when
- From Unavailable: ✓ Bought (choose shop, date, quantity, price) adds it to History, and optionally the spending journal and inventory, with price-change check; ↩ Back to list puts it back on the list for another shop; edit or remove
- Unavailable items are left out of the list, basket totals, checkout, sharing and "start a new list"

## 2026-12-16.6
- ⌚ Send to watch: shares the items still to buy (for the chosen shop, in aisle order) to Google Keep as one item per line, ready to turn into a checklist that shows on a Wear OS watch

## 2026-12-16.5
- New categories: Cheese, plus Rice, Pasta, Curry sauce, Tinned products, Sauces, Coffee, Breakfast cereal, Flour and Eggs to match supermarket aisles; "Dairy & eggs" is now "Dairy"; all in alphabetical order (Other last); automatic guesses updated and current list items re-sorted
- Shop aisle order: each shop can have its own category order (⚙ Edit shops → 🧭 Aisles); Aldi is set up in walk-round order. Choosing a shop with an aisle order lists its items in that order, with category headings

## 2026-12-16.4
- New shops: Tesco Convenience and Co-op
- History → 📈 Price changes: every item's price is compared with the last time it was bought (per item, so packs of different quantities compare fairly), listing date, item, shop, old → new price, change in £ and %; rises in red ▲, falls in green ▼
- Checkout reports how many price changes it found; price changes can be searched, filtered (rises / falls), sorted and exported to CSV

## 2026-12-16.3
- New shopping category: Clothing (socks, jeans, coats, shoes… are recognised automatically; not added to the inventory at checkout)
- Categories are now listed in alphabetical order everywhere, with "Other" last; categories edited in Settings stay alphabetical

## 2026-12-16.2
- Shopping journal: spending summary at the top – this week, this month, this year, last week, last month, last year, and average per week / month this year
- Bar graph of spending by week (8 weeks, 12 weeks, 6 months or 1 year) with average line; tap a bar to see that week's total and shops

## 2026-12-16.1
- 📅 button on every recipe in the list to put it straight into the planner; planner pop-up has quick day buttons (Today, Tomorrow, next 10 days) plus a date picker
- New shopping categories: Pastry, Dried fruit, Seasoning, Cleaning products, Health care, Cakes, Savoury, Snacks, Drink, Beer, Wine (plus Toiletries); "Drinks" renamed "Drink"; better automatic category guesses
- New shop: Zubr
- Comments field under the item name when adding/editing shopping items; shown on the list, searchable, shared and kept in history

## 2026-12-15.7
- Inventory archive: used-up items (via −1 or the new "Used up" button) move to 🗄 Archive instead of being deleted, recording the date used up
- Archive: search, sort, ↩ Reinstate (choose quantity, place, dates), add to shopping list, delete for good, empty archive; CSV export; included in backup
- Inventory place buttons wrap so every place and the archive are visible

## 2026-12-15.6
- Adding an item from the box at the top of the shopping list now opens the full item form (shop, quantity, price, category, tag) with the name filled in and sensible defaults
- ✎ edit button on every list item, and a hint explaining how to edit

## 2026-12-15.5
- Checkout now puts the bought items into the Inventory as well as History: each item is given a place (fridge, freezer, dry store, wine rack) or "Don't add", and your choice is remembered per item
- Items already in the inventory in the same place are topped up (quantity and value) instead of duplicated

## 2026-12-15.3
- Your own list of shops (starts with B&M, Tesco, Aldi, Lidl, Amazon, Waitrose, Poundland, Sainsbury's): add, delete and reorder under "Edit shops"
- Shop buttons on the shopping list show only that shop's items (with counts, plus a "No shop" button); the basket total and checkout follow the chosen shop
- Shop is now picked from your list everywhere (item, recipe copy, checkout)

## 2026-12-15.2
- Shopping price is now what you paid for the whole line (not per item); existing prices converted automatically

## 2026-12-15.1
- Shopping list rebuilt: shop, item, category (auto-guessed, editable), tag, quantity, price each and an in-basket tick box
- Running total bar: items in basket as a fraction of the list, basket cost, list total; filters by shop
- Checkout: records a journal entry (date, shop, spend by category, total, optional actual amount paid), moves the items to History and can add them to the Inventory
- Journal tab: month/year totals, search, sort, expand an entry, shop it again, CSV export
- History tab: every item bought, search and sort on all fields, "each item once" view, tick items to add to the current list or a new list, CSV export
- Copying a recipe to the list tags each item with the recipe name
- Existing list items are converted automatically; categories editable in Settings

## 2026-12-14.1
- New Inventory tab: fridge, freezer, dry store and wine rack (places editable in Settings) with item, quantity, unit, price, date bought and use-by / drink-by date
- Use-by warnings (expired / within 3 days) with a count on the tab, "Use soon" filter, search and sorting, total value
- −1 button to use one; when used up, remove and optionally add to the shopping list
- Adding a recipe to the shopping list unticks ingredients you already have in the inventory
- Inventory included in backup/restore and exportable as CSV

## 2026-12-09.1
- Find a recipe by name: type a title (e.g. from the Waitrose magazine), the app searches Waitrose / Tesco / BBC Good Food / any site and imports it
- Records the magazine as the origin ("Where you saw it") with the web page as the link – also when captured with the Save to Cooking bookmark
- If the site blocks importing, shows the matching pages to open and finish with the bookmark

## 2026-11-27.2
- "Save to Cooking" bookmark: captures a recipe from the page in your own browser, so it works on sites that block importing (Tesco, Waitrose…)
- Website import now tries every route (relays + reader service) instead of stopping at a blocked page, and explains what to do if all fail
- Pasted/page-text parsing skips nutrition, comments and "you may also like" sections and keeps "For the …" sub-headings

## 2026-11-27.1
- First release: recipes with origins, comments, tags, rating and favourites; import from website / pasted text / page source / file; search, tag filter and sorting; servings scaling; shopping list; weekly menu planner; conversions (weight, volume, oven/gas mark, cups→grams, tables); backup, restore and export; installable PWA with offline support and Android share target.
