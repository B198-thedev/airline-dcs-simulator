# Airline DCS Simulator (NDairlines)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-f7df1e?style=flat-square&logo=javascript&logoColor=black)
![Purpose](https://img.shields.io/badge/Purpose-Aviation%20Training%20Simulation-00b4d8?style=flat-square)

**[Live Demo (GitHub Pages)](https://b198-thedev.github.io/airline-dcs-simulator/)**

An interactive **Departure Control System (DCS)** learning simulation modeled around a fictional airline (**NDairlines**). Built for aviation interns, junior developers, and students exploring how passenger check-in interfaces and ground-operations admin dashboards work together.

> **Disclaimer:** This simulation is created strictly for educational purposes.

---

## Screenshots

| DCS Operations Admin Dashboard | Live Demo Landing Page |
| :---: | :---: |
| ![DCS Admin Dashboard](docs/screenshots/dcs-admin.png) | ![DCS Landing Page](docs/screenshots/dcs-landing.png) |

---

## Highlights

### 1. Passenger Portal & Cabin Seat Map (`anasayfa.html`)
- Interactive **Boeing 737-800 Economy & Business** cabin seat selection grid (`#seats`).
- Clear visual state management: *empty*, *selected (Economy/Business)*, *occupied*, and *unavailable*.
- Real-time selected seat list and dynamic total price summary.

### 2. DCS Operations Admin Panel (`admin_panel.html`)
- **Flight Operations Cards:** Track live flight states including *On Time*, *Delayed*, and *Boarding* with hover indicators and quick inspection.
- **Admin Seat Grid:** Manage cabin capacity and seat availability interactively.
- **Printable Boarding Passes:** Styled boarding pass cards with dedicated `@media print` layout rules.
- **Analytics & KPI Dashboard:** KPI metric cards, pivot summary tables (totals & subtotals), and interactive **bar, line, and donut charts** rendered via SVG and HTML5 Canvas with chart-type tabs.
- **Navigation & UX:** Collapsible sidebar with favorited shortcuts, search overlay results, and in-app notification panels.

---

## Repository Structure

```text
├── Departure Control System Learning Simulation/
│   ├── anasayfa.html      # Passenger-facing airline site & interactive seat map
│   ├── admin_panel.html   # Full DCS operations & analytics admin dashboard
│   ├── images/            # Airline branding & visual assets
│   └── README.md          # Short EN/TR training notice
└── index.html             # Live demo landing page linking both DCS modules
```

---

## Running Locally

No build step or dependencies required. Clone the repository and open either entry point in any modern browser:

```bash
git clone https://github.com/B198-thedev/airline-dcs-simulator.git
```

- Open `Departure Control System Learning Simulation/anasayfa.html` for the passenger experience.
- Open `Departure Control System Learning Simulation/admin_panel.html` for the operations admin dashboard.
