# EnergyAutonomy

Grid-aware energy autonomy monitoring and decision-support dashboard built with Vue 3, Tailwind CSS, Chart.js, and ApexCharts. Designed to visualize telemetry and autonomous control decisions logged by an n8n energy-autonomy agent via Airtable alongside local appliance and battery state.

<!-- TODO: Add live dashboard screenshot at docs/assets/dashboard-preview.png once connected to Airtable -->

## Architecture

```mermaid
flowchart LR
    A["n8n Grid-Aware Agent<br/>(Price & Irradiance Forecasts)"] --> B["Airtable<br/>(Decisions Table)"]
    B --> C["src/services/airtable.js<br/>(fetchDecisions)"]
    D["src/services/energyService.js<br/>(Local Telemetry & Appliances)"] --> E["EnergyDashboard<br/>(src/views/dashboard/Energy.vue)"]
    C --> E
    E --> F["DecisionCard, Price vs Solar,<br/>Actions Over Time & Recent Decisions"]
```

## Features

- **Latest Agent Decision Card (`DecisionCard.vue`):** Displays current action, rationale, electricity price (`€/kWh`), 60-minute average price/irradiance, cost trend (`Rising` / `Falling` / `Stable`), and `grid_stress` indicator.
- **Interactive Telemetry & Charts:** Local grid status, battery level, consumption history (`EnergyChart.vue`), Price vs. Solar (`apexchart` line chart), and Actions Over Time (`apexchart` scatter plot).
- **Appliance Control & Decision Log:** Toggleable appliance load state (`ApplianceControl.vue`) and tabular history (`RecentDecisionsTable.vue`).

## Tech Stack

- **Frontend:** Vue 3, Vue Router, Tailwind CSS, Headless UI
- **Visualization:** ApexCharts (`vue3-apexcharts`), Chart.js (`vue-chartjs`)
- **Data Integration:** Airtable REST API (`VITE_AIRTABLE_*` environment variables)
- **Tooling:** Vite, ESLint, Prettier

## Quickstart

```bash
npm install
cp .env.example .env
# Populate VITE_AIRTABLE_API_KEY, VITE_AIRTABLE_BASE_ID, and VITE_AIRTABLE_TABLE
npm run dev
```

## Project Structure

```text
├── src/
│   ├── components/       # DecisionCard, EnergyChart, ApplianceControl, RecentDecisionsTable
│   ├── services/         # airtable.js (Airtable fetch), energyService.js (local simulation)
│   ├── views/dashboard/  # Energy.vue main dashboard view
│   └── router/           # Vue Router configuration
├── .env.example          # Required Airtable environment variables
└── package.json
```
