# Snyder Home

Kitchen iPad dashboard for the Snyder house (pilot). Served with GitHub Pages.

- `index.html`: the app (dashboard, The Snyder Daily, recipe view)
- `data.json` (optional): daily content; replaces the built-in sample when present

## Daily editions (for any Claude session updating the screen)
- Put each day in `data/YYYY-MM-DD.json` (same shape as `data.json`). Plan a half week at once.
- `data.json` is used when its `date` is today, so editing it updates today's screen. When you change today's plan, update both `data.json` and that day's file.
- Keep the layout in `index.html` as approved; tap the clock on the iPad to load changes.
- Recipes show in a Delish-style layout. For the cleanest card, give the recipe `facts` ([["Yields","3 + lunches"],["Prep","20 min"],["Total","45 min"],["Daycare","OK"]]) and `ingredientGroups` ([{"name":"For the sauce","items":["3 tbsp soy", "..."]}]). Without them, "Label: a · b" ingredient lines are grouped automatically.
