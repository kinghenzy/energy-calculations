# HYLY PowerOS — Codex Instructions

You are building HYLY PowerOS: a cinematic, simulation-first energy intelligence calculator for Africa and global users.

The product should feel like:

- A mission control center for electricity intelligence
- A 16:9 YouTube presenter dashboard
- The Bloomberg Terminal for African Energy Intelligence

It must not feel like:

- A basic AC calculator
- A generic admin dashboard
- An Excel-style engineering tool

Always follow the visual and UX rules in `DESIGN_SYSTEM.md`.

## Product Goal

HYLY PowerOS helps users answer practical power questions before they waste money:

- Can my inverter run this AC?
- Will my generator trip when the AC starts?
- How long will my battery last during outage?
- How many days will my prepaid meter token last?
- How much fuel will my generator burn?
- How many solar panels do I need?
- What setup should I buy?
- How much can I save monthly?

The product must prioritize:

1. Visual clarity
2. Simulation-first UX
3. Region-specific African power realism
4. Buying recommendations
5. YouTube presenter readability
6. Trust, safety, and calculation transparency

## Tech Stack

Use:

- React
- TypeScript
- Vite
- TailwindCSS
- Zustand
- Framer Motion
- Recharts
- Lucide React

Architecture must be:

- Modular
- Component-driven
- Scalable
- Mobile responsive
- Easy to adapt into mobile apps or APIs later

## Layout Requirement

Default experience should be a 16:9 calculator dashboard.

The page should show the most important inputs, simulation, safety state, cost, and recommendations at a glance.

Avoid long scrolling for the main calculator experience.

Recommended layout:

```txt
LEFT:
Inputs, appliance selection, country/tariff settings

CENTER:
Energy flow simulation, AC surge, battery drain, voltage state

RIGHT:
Results, warnings, recommended setup, buying links
```

Use tabs or compact panels for:

- Quick Check
- AC Details
- Energy Price
- Battery / Inverter
- Generator / Fuel
- Solar Planner
- Recommendations

## Calculation Engine Rules

Do not put formulas inside UI components.

Use a dedicated calculation engine:

```txt
/engine
  battery.ts
  solar.ts
  inverter.ts
  surge.ts
  tariff.ts
  appliances.ts
  generator.ts
  recommendations.ts
```

Rules:

- Keep calculation logic separate from presentation
- Export typed functions from engine modules
- Use TypeScript interfaces for all inputs and outputs
- Validate and clamp impossible input values
- Comment complex formulas clearly
- Keep formulas testable without rendering React
- Let UI components consume results, not own the calculations

## Energy Price And Currency

Users must be able to change:

- Country
- Currency
- Unit price per kWh
- Nigeria DisCo
- Nigeria tariff band

Nigeria tariff presets should be editable because prices vary and change.

Include:

- Band A
- Band B
- Band C
- Band D
- Band E
- Custom

Always allow manual unit price override.

For other countries, allow custom currency and price per kWh.

## AC Details Input

Include a section where users can enter their AC nameplate details.

Fields:

- Brand
- Model
- HP
- BTU/h
- Power input watts
- Rated power input watts
- Current
- Rated current
- Voltage
- Frequency
- Inverter AC or standard AC
- Hours used per day
- Thermostat setting
- Fan usage
- Filter condition
- Room heat exposure

Example HYLY AC specs:

```txt
Brand: HYLY
Model: HY-SC12
Capacity: 12000 BTU/h
Current: 5.3A
Rated Current: 9.0A
Power Input: 1180W
Rated Power Input: 1720W
Voltage: 220-240V
Frequency: 50Hz
```

## Core MVP Features

Build the MVP around these:

- 16:9 presenter dashboard
- AC compatibility checker
- AC details/nameplate input
- Country, currency, tariff, and unit price controls
- Nigeria tariff band presets with custom override
- Startup surge simulator
- Battery runtime estimator
- Generator fuel burn estimator
- Prepaid meter survival calculator
- Solar panel sizing estimate
- Energy flow visualization
- Monthly savings estimate
- Buying recommendation panel
- WhatsApp, Amazon, and AliExpress outbound links

## Daily Value Features

The product should grow beyond AC into a daily power planning tool.

High-value features to add:

- Whole house load audit
- NEPA outage survival mode
- Daily energy budget
- Generator vs inverter vs solar cost comparison
- Room cooling simulator
- Dirty filter penalty
- Fan + AC efficiency mode
- Voltage drop warnings
- Appliance database
- Energy habit score
- Monthly savings challenge
- Shareable result card

## Appliance Database

Use real appliance profiles where possible.

Examples:

- HYLY EcoChill 1.5HP
- HYLY HY-SC12
- LG 1.5HP Dual Inverter
- Hisense 1HP
- Thermocool Freezer

Each profile should include:

- Brand
- Model
- Category
- Running watts
- Startup/rated watts
- Voltage
- BTU or HP where applicable
- Efficiency notes
- Recommended inverter range

## Buying Intelligence

Recommendations should connect calculations to purchase decisions.

Output examples:

```txt
Recommended Setup:

1. 1.5HP HYLY Inverter AC
2. 5KVA Pure Sine Wave Inverter
3. 2 x 200Ah Lithium Batteries
4. 6 x 550W Solar Panels

Estimated Runtime:
14 hours

Estimated Monthly Savings:
NGN 31,400

Estimated ROI:
11 months
```

Affiliate and lead routing:

- Nigeria: WhatsApp links
- Other countries: Amazon and AliExpress links
- Include budget, recommended, and premium options where useful

Encode WhatsApp messages safely.

## Trust And Safety UX

Every result should include:

- Visual safety state
- Simple explanation
- Engineering note
- Why it matters
- Next best action

Use states:

```txt
SAFE
WARNING
DANGER
```

Example:

```txt
SAFE
Your inverter can safely handle startup surge.
```

Example:

```txt
DANGER
Startup spike exceeds generator surge limit.
```

## Security Requirements

Keep the MVP low-risk.

Requirements:

- No user accounts in MVP
- No payment processing in MVP
- No database unless absolutely necessary
- No sensitive personal data collection
- No `dangerouslySetInnerHTML`
- Validate all form inputs
- Clamp numeric values to sane ranges
- Encode all URL parameters
- Use `rel="noopener noreferrer"` on external links
- Use HTTPS in production
- Add affiliate disclosure text
- Run dependency audit before deployment
- Keep dependencies minimal and reputable

No website can be guaranteed to have zero vulnerabilities, but the product must be built with a very small attack surface.

## Coding Rules

- Use reusable components
- Avoid giant files
- Keep UI and calculation logic separate
- Use semantic names
- Use typed interfaces
- Keep functions small and testable
- Use responsive constraints
- Avoid crowded layouts
- Prefer clear simulation and visual states over dense text

## Presenter Mode

Presenter mode is essential.

Requirements:

- 16:9 safe layout
- Large readable typography
- OBS-safe dark background
- Camera-safe margins
- No visible scrollbars
- Fullscreen calculator mode
- Keyboard slide navigation later
- Zoom focus mode later

Presenter mode should feel like Apple Keynote plus an engineering simulator.
