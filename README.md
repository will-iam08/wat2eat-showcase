<p align="center">
  <a href="https://wat2eat.app"><img src="public/gus-icon.png" width="96" height="96" alt="Wat2Eat's Goose Guide, Gus"></a>
</p>

<h1 align="center">Wat2Eat</h1>

<p align="center"><strong>Pick a place everyone wants to eat.</strong><br>A mobile food guide I built for students in Waterloo and Kitchener.</p>

<p align="center"><a href="https://wat2eat.app"><strong>Try Wat2Eat ↗</strong></a> · <a href="https://wat2eat.app/restaurants">Browse restaurants</a> · <a href="#how-i-built-it">Design notes</a></p>

## Lunch between classes

You're on campus near DC / MC. **Where can you get noodles within a 15-minute walk?**

<p align="center">
  <img src="docs/lunch-walk.svg" width="100%" alt="Example: from DC / MC, a 15-minute walking limit returns Song’s Lamian, an estimated 9 minutes away at about $15 CAD per person.">
</p>

<p align="center">
  <a href="docs/screenshots/mobile-home.webp"><img src="docs/screenshots/mobile-home.webp" width="31%" alt="Party: one diner selected, with options to invite friends or let Gus pick"></a>
  <a href="docs/screenshots/mobile-range.webp"><img src="docs/screenshots/mobile-range.webp" width="31%" alt="Range: the maximum walking time is set to 15 minutes"></a>
  <a href="docs/screenshots/mobile-pick.webp"><img src="docs/screenshots/mobile-pick.webp" width="31%" alt="Pick: Song’s Lamian with a 9-minute walk, estimated price of $15 CAD and a Get directions button"></a>
</p>

<p align="center"><sub>Party &nbsp; · &nbsp; Walking range &nbsp; · &nbsp; Your table’s pick<br>Tap any screen to enlarge. This is one sample result, not a live quote.</sub></p>

## The problem

A list of nearby places still leaves one question: **what works for this table?** On a short break, I want to see the walking time and price before I open directions. With friends, I want to narrow down the options without passing a restaurant list around the group chat.

1. **Party:** Go solo, pass one phone around, or invite friends with a link or QR code.
2. **Tastes:** Pick cuisines, dietary needs, and budgets. In a hurry? Use **Pick for me**.
3. **Range:** Start from a campus landmark and set a walking limit, or compare transit and driving.
4. **Pick:** Get one recommendation with reasons and a dish suggestion. Choose a runner-up or tap **Get directions**.

## How I built it

| Design question | What I changed |
| :--- | :--- |
| What belongs on the first screen? | The controls to start a table. Scroll down for **Today's pick**, project details, and credits. |
| What if someone declines GPS? | A campus landmark works without location access or an account. Sharing community preferences is a separate choice. |
| What does the price mean? | The pick shows an estimate per person. The suggested dish has its own price, so you can tell the two apart. |
| How did I check the flow? | I ran simulated phone sessions from party setup through the final pick, including a visit that declined both GPS and sharing. |

**Picking and browsing use different information.** I use a curated selection for dish suggestions and recommendations. The [regional directory](https://wat2eat.app/restaurants) lets you search by name or street. Its names and locations come from the [Region of Waterloo food inspection facilities dataset](https://open-kitchenergis.opendata.arcgis.com/datasets/RMW::food-inspection-facilities/about), which doesn't verify current menus or opening hours.

I set the product direction and used AI-assisted development and testing to iterate. Gus, the Goose Guide, gives the app a little Waterloo personality without adding another step.

---

Wat2Eat is an independent student project. Prices, travel times, and dietary tags are estimates. [Data, maps, credits, and privacy](https://wat2eat.app/legal).

This repository is a public project showcase. The production source is private.
