# Cooking

A phone-friendly, installable (PWA) kitchen app – no server, no accounts, no external libraries. All data is stored privately in the browser on your phone.

## Features

- **Recipes** – name, description, serves, prep/cook times, ingredients (with section headings), method, notes, photo link, star rating, favourites
- **Origins** – where each recipe came from: type (website, cookbook, family…), source, author and web link
- **Comments** – dated comments on every recipe
- **Import** – from a website address (reads schema.org recipe data used by most recipe sites), copy & paste text, pasted page source, or a shared `.recipe.json` / `.txt` file. Once installed on Android, use Chrome's **Share → Cooking** on any recipe page
- **Tags, search & sort** – filter by one or more tags or favourites; search everything or just name / tags / ingredients / origin / comments; sort by date added, name, recently updated, recently/most cooked, rating, quickest, tag or origin
- **Recipe tools** – scale servings (quantities adjust), tick off ingredients and steps, keep screen on while cooking, mark as cooked, share, duplicate
- **Shopping** – list with shop, item, category, tag, quantity, price and in-basket ticks; running basket total; shop timer with graphs of items, time and time per item; a prompt when an item you add is already in your history; optional use-by date when a perishable goes in the basket (passed to the inventory at checkout); checkout to a spending journal (by category) and purchase history; re-use history items in a new list; recipe items tagged with the recipe; search and sort on every field
- **Wine list** – Shopping → 🍷 Wine: date, shop, red/white, vineyard, type, country, year, wine of the week and normal price; add wines straight from purchase history
- **Weekly menu planner** – Breakfast / Lunch / Dinner (configurable), add recipes or free text, week navigation, copy last week, share the week
- **Conversions** – weight, volume (UK/US/metric), oven temperature °C / fan / °F / gas mark with table, cups → grams for common ingredients, handy reference tables
- **Inventory** – fridge, freezer, dry store and wine rack with quantity, price, date bought and use-by / drink-by warnings; used-up items go to the shopping list
- **Data** – full JSON backup (download or share), restore (merge or replace), export recipes to CSV or text, planner to CSV, shopping list to text

## Install

Host the folder on any HTTPS web server (GitHub Pages, or Nginx Proxy Manager on the Pi), open it in Chrome on Android and choose **Install app** / **Add to Home screen**.

To use GitHub Pages: repo **Settings → Pages → Deploy from branch → main / (root)**, then open `https://pgs32.github.io/cooking/`.

## Website import note

Browsers don't let a web app read other sites directly, so imports go through a public relay (allorigins / corsproxy / codetabs). You can set your own relay in **Data → Settings** (`{url}` is replaced with the page address). If a site still blocks it, use **Paste text** or **Page source**.

## Releasing a new version

Bump `VERSION` in both `index.html` and `sw.js`, add a line to `CHANGELOG.md`, commit and tag `vYYYY-MM-DD.N`.

## Also in this repo: 2027 planner

`/2027/` is a separate app – **2027** – for next year's home improvement projects, financial objectives and holidays, with timelines, cost estimates and priorities, plus a schedule of bills and subscriptions, goals, books, weight and alcohol tracking. Install it from `https://pgs32.github.io/cooking/2027/`. It keeps its own data and backups.
