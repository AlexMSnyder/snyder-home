# Snyder Home

Kitchen iPad dashboard for the Snyder house (pilot). Served with GitHub Pages.

- `index.html`: the app (dashboard, The Snyder Daily, recipe view)
- `data.json` (optional): daily content; replaces the built-in sample when present

## Daily editions (for any Claude session updating the screen)
- Put each day in `data/YYYY-MM-DD.json` (same shape as `data.json`). Plan a half week at once.
- `data.json` is used when its `date` is today, so editing it updates today's screen. When you change today's plan, update both `data.json` and that day's file.
- Keep the layout in `index.html` as approved; tap the clock on the iPad to load changes.
- Recipes show in a Delish-style layout. For the cleanest card, give the recipe `facts` ([["Yields","3 + lunches"],["Prep","20 min"],["Total","45 min"],["Daycare","OK"]]) and `ingredientGroups` ([{"name":"For the sauce","items":["3 tbsp soy", "..."]}]). Without them, "Label: a · b" ingredient lines are grouped automatically.

## Recipe standard (Dec 2026, Alex's rule): lead with mise en place, say what's prepped ahead, make clear when it all comes together
Recipes may include these fields (the screen shows them in this order; `**bold**` works in text):
- `facts`: at-a-glance pairs, e.g. [["Start","2:30"],["Hands-on","~1¾ hr"],["Dinner","6:00"],["Daycare","OK"]]
- `shop` (+ `shopNote`), `prepAhead` (+ `prepNote`): checklists
- `bowls`: mise en place, [{"tag":"A","name":"Aromatics","when":"goes in 3rd","items":["**4** garlic cloves, sliced"]}]
- `gamePlan`: clock timeline, [{"time":"5:35","lane":"stove|oven|","text":"...","big":false}]
- `cook`: sections, [{"title":"The stir-fry · 5:35","note":"...","steps":["one action", ["one action","while-this-cooks cue"]]}]
- `together` (+ `togetherNote`), `forTomorrow`: checklists
- keep `steps` (with `secs` timers) for the Step-by-step view and `ingredients` for the Prep list
