# Inside the Clock — Quartz Alarm Clock Dismantling

An interactive engineering exhibit documenting the physical dismantling and component study of an apple-shaped quartz alarm clock.

## Project overview

This project studies the electronic, electromagnetic and mechanical systems inside a quartz alarm clock. The clock's two main functions are explained separately:

- **Timekeeping:** battery → PCB / timing circuit → quartz timing reference → electromagnetic clock movement → gear train → hands.
- **Alarm:** alarm setting and control → buzzer winding → vibrating element → sound.

## Website

The project website is built with HTML, CSS and vanilla JavaScript. It includes:
- Responsive layout for desktop and mobile.
- Original complete-clock and opened-clock photographs.
- Searchable and filterable component explorer with 17 documented components.
- Separate timekeeping and alarm explanations.
- Dismantling overview, learning outcomes and chart guidance.

## Repository structure

```text
inside_the_clock/
├── index.html
├── assets/
│   ├── clock-front.png
│   ├── clock-opened.png
│   └── buzzer-coil.jpg
└── docs/
    ├── PROJECT_REPORT.md
    ├── CHART_GUIDE.md
    └── PRESENTATION_OUTLINE.md
```

## Run locally

Open `index.html` in a modern browser. No build step or external library is required.

## Publish with GitHub Pages

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`.
4. Save. GitHub Pages will publish the site at:

`https://nishanth14git.github.io/inside_the_clock/`

## Technical scope and verification

The component list retains the 17 entries from the earlier project website. The opened assembly photograph visibly shows the gear train, movement winding, plastic support frame and battery compartment. The buzzer-coil close-up shows a copper winding inside the buzzer housing.

Please verify each component name against the physical chart and actual connections before presenting it as confirmed. In particular, confirm the identity of the alleged miniature incandescent bulb and any separately labelled quartz resonator. A photo alone does not prove a component's circuit function.

The report does not claim measured clock accuracy, current consumption, an extracted circuit schematic, or successful tests that have not been recorded.

## Project outcomes

The teardown connects practical product study with:
- Electronic power and PCB interconnections
- Quartz timing references
- Electromagnetism and pulse-driven movement
- Gear reduction and mechanical motion transmission
- Conversion of electrical energy into audible output
- Technical documentation and presentation

## Author

**Nishanth B.**  
B.Tech — Robotics and Artificial Intelligence

---

*Educational engineering exhibit. Not a service or repair manual.*
