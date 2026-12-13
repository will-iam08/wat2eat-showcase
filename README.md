<p align="center">
  <a href="https://wat2eat.app"><img src="public/gus-icon.png" width="96" height="96" alt="Wat2Eat's official Goose Guide logo"></a>
</p>

<h1 align="center">Wat2Eat</h1>

<p align="center"><strong>Pick a place everyone wants to eat.</strong><br>A mobile food guide for students in Waterloo and Kitchener.</p>

<p align="center"><a href="https://wat2eat.app"><strong>Try Wat2Eat</strong></a> · <a href="https://wat2eat.app/restaurants">Browse restaurants</a></p>

<p align="center">
  <a href="docs/screenshots/mobile-home.webp"><img src="docs/screenshots/mobile-home.webp" width="248" alt="Wat2Eat mobile home with Goose Guide Gus and solo or group options"></a>
  <a href="docs/screenshots/mobile-range.webp"><img src="docs/screenshots/mobile-range.webp" width="248" alt="The walking-time slider set to a maximum of 15 minutes"></a>
  <a href="docs/screenshots/mobile-pick.webp"><img src="docs/screenshots/mobile-pick.webp" width="248" alt="A recommendation for Song's Lamian with a nine-minute walk, estimated price, and a suggested dish"></a>
</p>

## What I made

A restaurant list answers **what's nearby**. I wanted Wat2Eat to answer a different question: **what works for everyone at this table?** I designed it for the phone you have with you when you're hungry, not the laptop you left at home.

1. **Party:** Start solo, pass one phone around, or invite friends with a link or QR code.
2. **Tastes:** Pick cuisines, dietary needs, and budgets. In a hurry? Use **Pick for me**.
3. **Range:** Choose a campus landmark and set a walking limit, or compare transit and driving.
4. **Pick:** Get one recommendation, see why it fits and what you could order, or switch to a runner-up.

## How I built it

- **I separated recommendations from search.** The guide uses **59 curated restaurants** for more specific picks and dish suggestions. The separate directory makes **1,174 Waterloo and Kitchener places** searchable by name or street. It uses the [Region of Waterloo food inspection facilities dataset](https://open-kitchenergis.opendata.arcgis.com/datasets/RMW::food-inspection-facilities/about) for names and locations, not live menus or hours.
- **I made location optional.** You can start from a campus landmark without GPS or an account. Live GPS is opt-in, and sharing community preferences is a separate choice.
- **I iterated on real phone flows.** In one simulated mobile test, I skipped location and sharing, set a **$12 budget** and **15-minute walk**, and got a suggestion for an **estimated $11.99 dish** at a spot **9 minutes** away. The result also showed a higher typical price, which surfaced a design lesson: keep the suggested dish price distinct from the restaurant-wide estimate.

I set the product direction and used AI-assisted development and testing to iterate on the app. Goose Guide Gus gives the guide a local personality without adding steps to the decision.

---

Wat2Eat is an independent student project and is not affiliated with the schools or restaurants it lists. Prices, walking times, and dietary tags are estimates. [Data, maps, credits, and privacy](https://wat2eat.app/legal).
