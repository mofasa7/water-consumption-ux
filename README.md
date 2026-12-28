# Wasser — Water Consumption UX

**Mensch-Maschine-Interaktion coursework · HTW Berlin**

A mobile UX concept that helps people in tenant households understand their water consumption and develop more conscious everyday habits. This repository brings together the design report, interface mockups and a clickable browser simulation.

## The idea

Water consumption is easy to overlook when feedback arrives only with a bill. Wasser explores how a clear daily overview, useful comparisons and timely guidance could make consumption easier to understand and act on.

The coursework followed a user-centered design process: focus-group findings and dot voting informed the feature priorities, followed by low-fidelity prototyping and interface design. The concept emphasizes glanceable information and low cognitive load.

## Interactive preview

The simulation makes the design explorable without a water meter or backend:

- **Overview:** daily consumption, a goal ring and usage by category.
- **Statistics:** weekly and monthly charts, a usage breakdown and a sample household comparison.
- **Saving tips:** practical suggestions that can be saved locally.
- **Alerts:** contextual reminders with read/unread states.
- **Profile:** an adjustable daily goal, a concept preview of reward points and a reset control.

Use **“Wassernutzung simulieren · +10 L”** to see how additional usage changes the dashboard. Preferences and saved tips remain in the browser's local storage.

### Run locally

With Node.js installed, run from the repository root:

```sh
node simulation/server.cjs
```

Open **http://localhost:5183**. No package installation or build step is required. You can also open `simulation/index.html` directly in a modern browser; local storage behavior may vary for file URLs.

## Coursework and portfolio context

Developed in the **Mensch-Maschine-Interaktion (Human–Computer Interaction)** module at **HTW Berlin**. The design report documents the group coursework; this portfolio version includes an AI-assisted interactive implementation of the concept for demonstration.

**Coursework:** Team project · **Portfolio:** Mohammed Al-Sanabani

## Repository guide

| Path | Contents |
| --- | --- |
| `simulation/` | Standalone HTML, CSS and JavaScript demo, plus a small Node.js local server |
| `design-report.md` | Original German design report |
| `Abbildungen/` | Interface concepts and navigation diagrams |
| `Abbildungen_LowFi/` | Low-fidelity mockups |
| `figma-screenshots/` | Screenshots of the Figma design |

## Scope

This is a **coursework prototype**, not a connected monitoring product. All consumption values, household comparisons, alerts and reward points are simulated. There is no live API, meter integration, authentication, actual push delivery or redeemable reward system. The simulation demonstrates interactions; it does not validate real-world savings.

**Tools:** Figma · HTML · CSS · JavaScript · Node.js
