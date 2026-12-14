# Changelog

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
