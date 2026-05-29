# Data Model

## Folders

```txt
/src/data
  appliances.ts
  countries.ts
  currencies.ts
  products.ts
  tariffs.ts
```

## Country

```ts
export interface CountryProfile {
  code: string;
  name: string;
  defaultCurrency: string;
  defaultUnitPricePerKwh: number;
  supportsTariffBands: boolean;
}
```

Example:

```ts
{
  code: "NG",
  name: "Nigeria",
  defaultCurrency: "NGN",
  defaultUnitPricePerKwh: 209.5,
  supportsTariffBands: true
}
```

## Currency

```ts
export interface CurrencyProfile {
  code: string;
  symbol: string;
  name: string;
}
```

Starter currencies:

- NGN
- USD
- GBP
- EUR
- GHS
- KES
- ZAR
- AED

## Tariff Preset

```ts
export interface TariffPreset {
  id: string;
  countryCode: string;
  label: string;
  band?: "A" | "B" | "C" | "D" | "E" | "CUSTOM";
  unitPricePerKwh: number;
  currencyCode: string;
  notes: string;
  editable: boolean;
}
```

Nigeria starter presets should be treated as editable estimates.

```txt
Band A: 209.5 NGN/kWh
Band B: 206 NGN/kWh
Band C: 181 NGN/kWh
Band D: 157 NGN/kWh
Band E: 130 NGN/kWh
Custom: user input
```

Add a note:

```txt
Tariffs vary by DisCo, band, and date. Confirm with your utility provider and adjust the unit price if needed.
```

## AC Nameplate

```ts
export interface AcNameplate {
  brand: string;
  model: string;
  horsepower?: number;
  btuPerHour?: number;
  runningWatts: number;
  startupWatts: number;
  currentAmps?: number;
  ratedCurrentAmps?: number;
  voltageMin?: number;
  voltageMax?: number;
  frequencyHz?: number;
  isInverterAc: boolean;
}
```

Example from HYLY image:

```ts
{
  brand: "HYLY",
  model: "HY-SC12",
  horsepower: 1.5,
  btuPerHour: 12000,
  runningWatts: 1180,
  startupWatts: 1720,
  currentAmps: 5.3,
  ratedCurrentAmps: 9.0,
  voltageMin: 220,
  voltageMax: 240,
  frequencyHz: 50,
  isInverterAc: false
}
```

## Appliance

```ts
export interface ApplianceProfile {
  id: string;
  name: string;
  category: "AC" | "Fridge" | "Freezer" | "Pump" | "Fan" | "Lighting" | "TV" | "Router" | "Other";
  runningWatts: number;
  startupWatts?: number;
  defaultHoursPerDay: number;
  notes?: string;
}
```

Starter appliances:

- HYLY HY-SC12
- HYLY EcoChill 1.5HP
- LG 1.5HP Dual Inverter
- Hisense 1HP
- Thermocool Freezer
- Fridge
- Pump
- Ceiling fan
- Standing fan
- LED bulb
- TV
- Router

## Product Recommendation

```ts
export interface ProductRecommendation {
  id: string;
  name: string;
  category: "AC" | "Inverter" | "Battery" | "SolarPanel" | "Generator" | "Accessory";
  tier: "Budget" | "BestMatch" | "Premium";
  countryCodes: string[];
  minLoadWatts?: number;
  maxLoadWatts?: number;
  priceEstimate?: number;
  currencyCode?: string;
  whatsappUrl?: string;
  amazonUrl?: string;
  aliexpressUrl?: string;
  notes?: string;
}
```

## Affiliate Link Rules

Nigeria:

- Primary CTA should be WhatsApp.
- Message should include calculated setup summary.

Global:

- Show Amazon and AliExpress where available.
- Links must open in a new tab.
- Use `rel="noopener noreferrer"`.

## Result Model

```ts
export interface CalculatorResult {
  status: "SAFE" | "WARNING" | "DANGER";
  costPerDay: number;
  costPerMonth: number;
  kwhPerDay: number;
  batteryRuntimeHours: number;
  prepaidDaysRemaining: number;
  generatorDailyFuelCost: number;
  requiredSolarPanels: number;
  recommendationSummary: string;
  warnings: string[];
  nextActions: string[];
}
```

