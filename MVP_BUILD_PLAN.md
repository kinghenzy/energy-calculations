# HYLY PowerOS MVP Build Plan

## Build Objective

Build a production-ready MVP of HYLY PowerOS as a 16:9 simulation-first energy calculator.

The first version should help users answer:

- Can my AC run on this inverter?
- Will startup surge cause problems?
- How long will my battery last?
- How much will my AC cost daily and monthly?
- How many days will prepaid units last?
- How much fuel will my generator burn?
- How many solar panels do I need?
- What setup should I buy?

## Phase 1: Foundation

Create or refine:

- App shell
- 16:9 dashboard frame
- Tab system
- Global state store
- Calculation engine modules
- Data folders for tariffs, countries, appliances, and products
- Reusable cards, sliders, selects, status badges, and metric panels

Required folders:

```txt
/src
  /components
  /engine
  /store
  /data
  /utils
  /types
```

## Phase 2: Core Calculator

Build these tabs:

- Quick Check
- AC Details
- Energy Price
- Battery / Inverter
- Generator / Fuel
- Solar Planner
- Recommendations

Each tab must update the same shared calculation result.

## Phase 3: Simulation Layer

Add visual simulation:

- AC startup surge spike
- Energy flow line
- Battery drain bar
- Voltage stability indicator
- Generator strain meter
- Prepaid meter survival meter
- Solar charge estimate

Animations must be smooth, subtle, and performant.

## Phase 4: Buying Intelligence

Add:

- Recommended setup
- Budget option
- Best match option
- Premium option
- WhatsApp lead button
- Amazon affiliate button
- AliExpress affiliate button
- Affiliate disclosure

Outbound links must be encoded and safe.

## Phase 5: Trust Layer

Each result should include:

- SAFE, WARNING, or DANGER state
- Simple explanation
- Engineering note
- Why this matters
- Next best action

## Phase 6: Responsive Fallback

Desktop and YouTube mode should prioritize 16:9.

Mobile should use stacked cards:

1. Summary
2. Inputs
3. Simulation
4. Recommendations

## MVP Acceptance Criteria

- Main calculator fits within a 16:9 desktop viewport with minimal scrolling.
- User can manually change currency and unit price.
- Nigeria tariff bands are selectable and editable.
- User can enter AC nameplate details.
- Compatibility checker updates instantly.
- Battery, generator, prepaid, solar, and cost estimates update instantly.
- Buying links generate safe outbound URLs.
- No formulas live inside React UI components.
- No console errors in browser.
- Site builds successfully.

## Suggested Implementation Order

1. Data model and engine types
2. Tariff and currency controls
3. AC details tab
4. Inverter and surge engine
5. Battery runtime engine
6. Prepaid and tariff engine
7. Generator fuel engine
8. Solar sizing engine
9. Recommendation engine
10. 16:9 UI layout polish
11. Security and accessibility review

