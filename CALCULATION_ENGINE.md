# Calculation Engine Specification

## Engine Principle

All formulas must live in `/src/engine`.

UI components should only pass typed inputs to engine functions and render typed outputs.

## Engine Modules

```txt
/src/engine
  appliances.ts
  battery.ts
  generator.ts
  inverter.ts
  recommendations.ts
  solar.ts
  surge.ts
  tariff.ts
  validation.ts
```

## Shared Concepts

### Energy

```txt
kWh = watts * hours / 1000
```

### Cost

```txt
cost = kWh * unitPricePerKwh
```

### Monthly Estimate

```txt
monthlyCost = dailyCost * 30
```

Use 30 days by default, but allow future configuration.

## AC Cost Engine

Inputs:

- runningWatts
- hoursPerDay
- unitPricePerKwh
- thermostatSetting
- fanEnabled
- filterCondition
- roomHeatLevel

Outputs:

- kWhPerDay
- costPerDay
- costPerMonth
- habitSavingsEstimate
- efficiencyNotes

Suggested adjustment assumptions:

- Every 1 degree Celsius raised from 16C saves approximately 6% to 8%.
- Use 7% as default estimate.
- Dirty filters can increase consumption by up to 25%.
- Fan support can allow higher thermostat setting and reduce cooling strain.
- High heat exposure increases cooling time and cost.

These should be editable constants, not hard-coded magic numbers inside UI.

## Surge Engine

Inputs:

- runningWatts
- startupWatts
- inverterWatts
- generatorSurgeWatts

Outputs:

- surgeRatio
- inverterHeadroomWatts
- inverterHeadroomPercent
- generatorHeadroomWatts
- status
- message

Status rules:

```txt
DANGER:
startupWatts > inverterWatts
or startupWatts > generatorSurgeWatts

WARNING:
headroomPercent < 25

SAFE:
headroomPercent >= 25
```

## Battery Runtime Engine

Inputs:

- batteryVoltage
- batteryAh
- batteryCount
- batteryType
- depthOfDischarge
- inverterEfficiency
- loadWatts

Formula:

```txt
totalWh = batteryVoltage * batteryAh * batteryCount
usableWh = totalWh * depthOfDischarge * inverterEfficiency
runtimeHours = usableWh / loadWatts
```

Default assumptions:

- Lithium depth of discharge: 0.8
- Tubular/lead-acid depth of discharge: 0.5
- Inverter efficiency: 0.9

Outputs:

- totalWh
- usableWh
- runtimeHours
- status
- explanation

## Prepaid Meter Survival Engine

Inputs:

- availableKwh
- tokenValue
- unitPricePerKwh
- dailyKwh

If user enters token value:

```txt
availableKwh = tokenValue / unitPricePerKwh
```

Survival:

```txt
daysRemaining = availableKwh / dailyKwh
```

Outputs:

- availableKwh
- dailyKwh
- daysRemaining
- costPerDay
- warning

## Generator Fuel Engine

Inputs:

- generatorKva
- loadWatts
- fuelPricePerLiter
- litersPerHourAtLoad
- hoursPerDay

MVP formula:

```txt
dailyFuelLiters = litersPerHourAtLoad * hoursPerDay
dailyFuelCost = dailyFuelLiters * fuelPricePerLiter
monthlyFuelCost = dailyFuelCost * 30
```

Future version can estimate liters per hour from generator size and load percentage.

Outputs:

- loadPercent
- dailyFuelLiters
- dailyFuelCost
- monthlyFuelCost
- strainStatus

## Solar Engine

Inputs:

- dailyWh
- peakSunHours
- systemEfficiency
- panelWatts

Panel sizing:

```txt
requiredPanelWatts = dailyWh / (peakSunHours * systemEfficiency)
panelCount = ceil(requiredPanelWatts / panelWatts)
```

Default assumptions:

- Peak sun hours: 4.5
- Solar system efficiency: 0.75
- Common panel watts: 550W

Outputs:

- requiredPanelWatts
- panelCount
- chargeEstimate
- notes

## Tariff Engine

Inputs:

- countryCode
- currencyCode
- tariffBand
- unitPricePerKwh
- customUnitPrice

Rules:

- Always allow custom override.
- Presets are estimates, not final truth.
- Display editable tariff values.

Outputs:

- currencySymbol
- effectiveUnitPrice
- tariffLabel
- disclosure

## Recommendation Engine

Inputs:

- AC details
- inverter result
- battery result
- prepaid result
- generator result
- solar result
- country
- budget preference

Outputs:

- recommended AC
- recommended inverter
- recommended batteries
- recommended solar panels
- recommended generator
- accessories
- WhatsApp message
- affiliate links
- warning notes

Recommendation categories:

- Budget
- Best Match
- Premium

## Validation Rules

Clamp values:

- watts: 0 to 50000
- voltage: 90 to 260
- hours per day: 0 to 24
- kWh price: 0 to 10000
- battery Ah: 0 to 2000
- battery count: 1 to 64
- depth of discharge: 0.1 to 1
- inverter efficiency: 0.5 to 1

Never divide by zero. Use safe minimums inside engine functions.

