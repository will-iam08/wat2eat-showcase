<p align="center">
  <a href="https://wat2eat.app"><img src="public/gus-icon.png" width="96" height="96" alt="Wat2Eat's official Goose Guide logo"></a>
</p>

<h1 align="center">Wat2Eat</h1>

<p align="center"><strong>Pick a place everyone wants to eat.</strong><br>A mobile food guide I built for students in Waterloo and Kitchener.</p>

<p align="center"><a href="https://wat2eat.app"><strong>Try Wat2Eat</strong></a> · <a href="https://wat2eat.app/restaurants">Browse restaurants</a></p>

<p align="center">
  <a href="docs/screenshots/mobile-home.webp"><img src="docs/screenshots/mobile-home.webp" width="244" alt="Wat2Eat's English mobile homepage with Gus and solo or group options"></a>
  <a href="docs/screenshots/mobile-range.webp"><img src="docs/screenshots/mobile-range.webp" width="244" alt="A walking-time slider set to a 15-minute maximum"></a>
  <a href="docs/screenshots/mobile-pick.webp"><img src="docs/screenshots/mobile-pick.webp" width="244" alt="A restaurant pick for Song's Lamian, showing an estimated price and walking time"></a>
</p>

<p align="center"><sub>One phone-sized walkthrough: start a table, set walking range, and get a pick.</sub></p>

## The problem

When everyone is hungry, a list of nearby places still leaves one question: **what works for this table?** Wat2Eat is designed for the phone you have with you, not the laptop you left at home.

1. **Party:** Go solo, pass one phone around, or invite friends with a link or QR code.
2. **Tastes:** Pick cuisines, dietary needs, and budgets. In a hurry? Use **Pick for me**.
3. **Range:** Start from a campus landmark and set a walking limit, or compare transit and driving.
4. **Pick:** Get one recommendation with reasons and a dish suggestion, or switch to a runner-up.

## How I built it

- **Designed for the first tap.** The first screen shows the controls that get a table started. Today's pick, project information, and credits sit below it, so they're available without competing with the main actions.
- **Separated recommendations from browsing.** Curated restaurants support more specific picks and dishes. The regional directory is searchable by name or street and uses the [Region of Waterloo food inspection facilities dataset](https://open-kitchenergis.opendata.arcgis.com/datasets/RMW::food-inspection-facilities/about) for listings and locations, not live menus or hours.
- **Kept location optional.** Campus landmarks work without GPS or an account. Live GPS and sharing community preferences are separate, optional choices.
- **Tested the complete mobile flow.** I checked the path from party setup to walking range to recommendations with simulated phone sessions, including a visit that declined GPS and sharing. A restaurant-wide price estimate and the price of a suggested dish answer different questions, so the UI distinguishes them.

I set the product direction and used AI-assisted development and testing to iterate. Goose Guide Gus gives the app a local personality without adding steps to the decision.

---

This repository is a public project showcase. The production source is private. Wat2Eat is an independent student project; prices, walking times, and dietary tags are estimates. [Data, maps, credits, and privacy](https://wat2eat.app/legal).
