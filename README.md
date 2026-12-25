# House Airflow Planner

> **Disclaimer: this project was generated entirely by AI.**
> Every line of code in this repository, the heating and cooling model behind it, the sample floor plans, and this README were written by Claude, an AI model made by Anthropic, in a back-and-forth chat. I described what I wanted, tried it out, and reported problems; I did not write the code, and no HVAC engineer or other professional has reviewed it.
>
> Treat its numbers as rough estimates for comparing ideas, not as engineering results. Don't use it to size, buy, or install equipment, or for permits. Get a proper Manual J load calculation, Manual S equipment selection, and Manual D duct design from a qualified HVAC contractor before you spend money. The software is provided as is, with no warranty of any kind. You use it at your own risk.

A single-page web app for sketching a house floor by floor, placing its ducts, returns, and mini-splits, and seeing how air and heat move through it on a hot summer day and a cold winter night. Everything runs in your browser: no install, no account, no server.

## What it does

**Floor plans**
- Draw rooms as rectangles with their own ceiling heights, or start from a sample plan: two-story, split-level, or a 1966 tri-level with a tuck-under garage.
- Make L-shaped and other odd rooms by joining sections. Joined sections act as one room.
- Stack several floors, including split-levels with half-buried lower levels. You can choose which floor sits directly on top of which.
- Garages, vaulted ceilings, slab, crawlspace, and basement foundations.

**Building shell**
- House-wide wall, ceiling, and floor insulation, with separate settings for any individual wall, ceiling, or floor.
- Windows by size, direction, glass type, and shading. Air tightness from tight to leaky.

**Air and equipment**
- Supply registers with round or rectangular ducts, a register face size, mounting, duct length, and where the duct runs (attic, crawlspace, garage, inside). Return grilles by size, with the duct behind them.
- Supply trunks drawn on the plan from the air handler's outlet, rectangular or round, that branch and step down in size. Elbows and tees in the trunk count against the runs past them.
- Branches tapped off a trunk wherever you place the tap (or at the nearest point), or a run straight from the air handler. Each run can be rigid metal or flex, with extra 90° bends.
- Doors open or closed, with undercuts, transfer grilles, and jumper ducts. Stairs carry air between floors.
- Transfer ducts between rooms or floors, passive or with a booster fan.
- Furnace with AC, a heat pump (with capacity at 47, 17, and 5°F and an optional backup-heat lockout), ductless mini-split heads with their own settings and thermostats, or a ductless-only house.

**Results**
- Room-by-room heating and cooling loads on design days, with where each room's heat comes from or goes.
- A 24-hour simulation of every room's temperature, with the thermostat cycling the system, plus animated airflow on the plan.
- Airflow each register delivers against what its room needs, the heat it brings in or removes, duct losses, and room pressure when doors are shut. A Ducts view shows the airflow and air speed in every trunk and run.
- A Fixes list of problems it finds, many with a one-click change to try. Also a seasonal damper plan, an equipment size check, and a heat pump balance point chart.

**Editing**
- Undo and redo, a right-click menu, copy and paste (including onto another floor), duplicate, rotate, mirror, and keyboard shortcuts (press `?` in the app).
- Save a house to a `.json` file and open it again later or on another computer.

## Using it

Open `index.html` in a recent desktop or mobile browser. There's no build step.

To host it on GitHub Pages: in your repository go to **Settings → Pages**, set the source to **Deploy from a branch**, pick your main branch and the root folder, and save. The app will be at `https://<your-username>.github.io/<repository-name>/`.

## Where your data goes

Houses you create are saved in your browser's local storage, on that device and for that website only. Clearing your browser's site data deletes them, so use **House → Save file** to keep a backup.

Your house data is never sent anywhere. The only thing the page loads from the internet is the Geist font from Google Fonts; without it, the app falls back to a system font.

## How the model works, and its limits

The calculations are simplified versions of the methods HVAC designers use, written by an AI and not checked against professional software. In particular:

- Loads follow a simplified Manual J-style approach: heat through walls, ceilings, floors, and windows, sun through glass from a clear-sky model, air leakage, people, and appliances. Design temperatures come from a short list of cities or values you enter.
- Each room has a single temperature. The warm and cool spots shaded inside a room are an estimate spread from that temperature, not a simulation of air movement. Warm air collecting near the ceiling is only approximated through how well each register type mixes the room.
- Duct airflow uses a simplified model of duct and register sizes, run lengths, trunk capacity, return capacity, and room pressure. It doesn't model static pressure, fittings, or fan curves in detail.
- Humidity isn't simulated. Moisture removal is only counted when sizing cooling equipment.
- Air moving between rooms and floors through doors, stairs, and transfer ducts uses simple rules of thumb for buoyancy and mixing.
- Equipment performance, including heat pump and mini-split output in the cold, comes from typical curves unless you enter your own ratings.

Expect the results to show which rooms run hot or cold and why, and to compare one change against another. Don't expect them to match a professional load calculation or your utility bills exactly.

## Files

- `index.html`: the whole app, in one file
- `README.md`: this file

## Credits

Designed and written entirely by Claude (Anthropic), in conversation with the repository owner.
