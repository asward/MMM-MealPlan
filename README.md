# Meal Plan - [Magic Mirror Module](https://github.com/MichMich/MagicMirror)
Provides a simple, rolling,  week long list for meal planning. Meal names and scheudle is created via web interface hosted as part of the Magic mirror. An unplanned day can be configured to remain unplanned ("???") or randomly selected from existing meal names.

![Planned Meals on the Mirror](./images/Sample_Meal_Plan.png)

![Web interface for editing meals and plan](./images/edit_mealplan.png)


## Installation
```bash
cd ~/MagicMirror/modules/
git clone https://github.com/asward/MMM-MealPlan.git
cd ./MMM-MealPlan
npm install
```

## Using the module
To use this module, add it to the modules array in the `config.js` file
```javascript
modules: [
    {
        module: "MMM-MealPlan",
        position: "lower_left"
    }
]
```
You can create, delete or edit announcements using a modern web browser and visiting http://your-mirror-host/mealplan. 

## Configuration
| Option | Default | Description |
| --- | --- | --- |
| `source` | `"local"` | Where the plan comes from. `"local"` uses the built-in web UI at `/mealplan`. `"hhhl"` pulls the plan from [HowHotHowLong](https://www.howhothowlong.com). |
| `num_days` | `7` | Number of days to show, starting today. |
| `updateInterval` | `3600000` | How often to refresh the plan, in milliseconds. |
| `hhhl.baseUrl` | `"https://www.howhothowlong.com"` | HowHotHowLong server. Override only for a self-hosted instance. |
| `hhhl.apiKey` | `""` | HowHotHowLong API key (`hhhl_...`). Required when `source` is `"hhhl"`. |
| `hhhl.meal` | `""` | Optional meal-name filter, such as `"Dinner"`. Empty shows every meal of the day. |

### Using HowHotHowLong
Create an API key in HowHotHowLong under your account's API keys page, then:
```javascript
{
    module: "MMM-MealPlan",
    position: "lower_left",
    config: {
        source: "hhhl",
        num_days: 7,
        updateInterval: 15 * 60 * 1000,
        hhhl: {
            apiKey: "hhhl_...",
            meal: "Dinner"
        }
    }
}
```
Each day shows the meal's items (for example `Tacos, Rice`). Days with several meals show `Lunch: Soup; Dinner: Tacos`, and days with nothing planned show `???`. If a refresh fails, the mirror keeps the last plan it loaded and the error is logged by the node helper. In this mode `/mealplan` shows a link to HowHotHowLong instead of the local editor.

### Testing the API with Bruno
The `bruno/` folder is a [Bruno](https://www.usebruno.com/) collection for the HHHL API. Open it in Bruno, pick the Production or Local environment, and set the secret `apiKey` variable to your `hhhl_...` key. It covers key info, today, a single date, the next 7 days (the same request this module makes), a list of dates, and a bad-key check. From the command line: `npx @usebruno/cli run --env Production --env-var apiKey=hhhl_...` inside `bruno/`.


## Feature Plans
- [ ] Track last used date/meal frequency
- [ ] Add Ingredients List
- [ ] Add Sidedish selections
- [ ] Link web interface with MagicMirror calendar items (Holidays, and events, etc.)
- [ ] Pull Meals/Recipes from existing APIs (?)

## LICENSE

The MIT License (MIT)
=====================

Copyright © 2016 PtrBld

Permission is hereby granted, free of charge, to any person
obtaining a copy of this software and associated documentation
files (the “Software”), to deal in the Software without
restriction, including without limitation the rights to use,
copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the
Software is furnished to do so, subject to the following
conditions:

The above copyright notice and this permission notice shall be
included in all copies or substantial portions of the Software.

**The software is provided “as is”, without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or the use or other dealings in the software.**
