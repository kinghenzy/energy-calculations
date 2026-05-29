# Design System

## UX Philosophy

Every calculation should feel alive.

Users should see:

- Overload risk
- Startup surges
- Battery drain
- Solar charging
- Voltage instability
- Efficiency gains

Do not only display numbers.

Visualize:

- Flow
- Strain
- Savings
- Danger
- Efficiency

Use animated progress bars, flow diagrams, energy pulses, and live telemetry cards.

## African Power Grid Realism

Build region-specific intelligence for African power realities.

Western energy assumptions are not enough. The product must account for:

- Unstable voltage
- Generator usage
- Prepaid meters
- Low-voltage starts
- Fuel costs
- Grid outages

Required modules:

- Voltage Drop Simulation
  - 140V scenarios
  - 160V scenarios
  - Unstable grid behavior
- Generator Fuel Burn Estimator
  - Liters per hour
  - Fuel cost per day
- Prepaid Meter Survival Mode
  - Answer: "How many days will this last?"
- NEPA Outage Mode
  - Battery runtime during outage

This should feel like region-specific energy intelligence, not a generic power calculator.

## Presenter Mode

Presenter mode is content infrastructure for YouTube recording.

Requirements:

- Large readable typography
- Fullscreen calculator mode
- Keyboard slide navigation
- Zoom focus mode
- OBS-safe layout
- Camera-safe margins
- No scrollbars
- Dark background for recording

Presenter mode should feel like Apple Keynote plus an engineering simulator.

## Trust Layers

People trust visuals when they are clear, specific, and explain the reasoning behind the result.

Use:

- Certification badges
- Calculation explanations
- Engineering notes
- "Why this matters" callouts
- Animated safety indicators

Safety states should be direct and human-readable.

Example safe state:

```txt
SAFE
Your inverter can safely handle startup surge.
```

Example danger state:

```txt
DANGER
Startup spike exceeds generator surge limit.
```

Trust layers should make the platform feel authoritative, educational, and transparent.

## Buying Intelligence

The product should evolve from "here is a calculator" to "here is what you should buy."

Recommendation outputs should connect calculations to practical purchase decisions.

Example recommended setup:

```txt
Recommended Setup:

1. 1.5HP HYLY Inverter AC
2. 5KVA Pure Sine Wave Inverter
3. 2 x 200Ah Lithium Batteries
4. 6 x 550W Panels

Estimated Runtime:
14 hours

Estimated Monthly Savings:
NGN 31,400

Estimated ROI:
11 months
```

Buying intelligence should support:

- AC recommendations
- Inverter recommendations
- Battery recommendations
- Solar panel recommendations
- Runtime estimates
- Monthly savings estimates
- ROI estimates
- Affiliate revenue
- Wholesaler conversions
- WhatsApp leads
- Consultation sales

## Calculation Engine

Build a real calculation engine.

Do not bury formulas inside UI components.

Use a dedicated engine layer:

```txt
/engine
  battery.ts
  solar.ts
  inverter.ts
  surge.ts
  tariff.ts
  appliances.ts
```

Engine rules:

- Keep calculation logic separate from presentation components
- Export typed functions from each engine module
- Use TypeScript interfaces for inputs and outputs
- Comment complex formulas clearly
- Keep formulas testable without rendering React
- Let UI components consume calculation results, not own the calculation logic
- Support cleaner scaling
- Keep logic reusable across product surfaces
- Enable future mobile app support
- Enable future API support

## Energy Flow Visualization

Energy flow visualization should become a signature product feature.

Show electricity as a living system, not a static result.

Example flow:

```txt
GRID
  |
  v
AVR
  |
  v
INVERTER
  |
  v
BATTERY
  |
  v
AC
```

Use:

- Animated energy pulses
- Directional flow lines
- Live power state changes
- Safe, warning, and danger color states
- Component-level strain indicators
- Real-time updates as user inputs change

## Real Appliance Database

Use a real appliance database instead of only generic categories.

Examples:

- LG 1.5HP Dual Inverter
- HYLY EcoChill
- Hisense 1HP
- Thermocool Freezer

The database should auto-populate:

- Running watts
- Startup surge
- Efficiency assumptions
- Category
- Recommended inverter range
- Notes or warnings where useful

This improves usability because users can select familiar appliances instead of guessing technical values.

## Wow in 5 Seconds

When users land, they should instantly think:

```txt
This looks expensive.
```

Prioritize:

- Large hero metrics
- Motion
- Glow
- Animated telemetry
- Cinematic spacing
- Clean hierarchy

Avoid:

- Crowded widgets
- Tiny text
- Engineering clutter

## Product Positioning

HYLY PowerOS is:

```txt
The Bloomberg Terminal for African Energy Intelligence.
```

## Spacing Scale

Use the following spacing scale:

- 4px
- 8px
- 12px
- 16px
- 24px
- 32px
- 48px
- 64px

## Border Radius

- Cards: 24px
- Inputs: 16px
- Buttons: 14px

## Glow Rules

Primary glow:

```css
0 0 40px rgba(124, 255, 107, 0.15)
```

Blue glow:

```css
0 0 40px rgba(0, 194, 255, 0.15)
```

## Animation Rules

- Transitions: 220ms ease
- Avoid bounce animations
- Use smooth fades only
- Use subtle scale on hover
- KPI counters should animate upward

## Card Hierarchy

Level 1:

- Main calculators

Level 2:

- Metric cards

Level 3:

- Support info panels

Never mix hierarchy styles.
