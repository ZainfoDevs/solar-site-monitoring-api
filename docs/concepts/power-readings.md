# Power Readings

A power reading records a solar panel's measured power output in watts at a specific time.

The API associates each reading with a solar panel, allowing clients to retrieve the panel's recorded output over time.

## Relationship Between Solar Panels and Power Readings

The API models a **one-to-many relationship** between solar panels and power readings:

- One solar panel can have multiple power readings.
- Each power reading belongs to one solar panel.

For example, a solar panel identified as `SP-101` might have the following readings:

```text
SP-101
├── Reading 1: 350 W
├── Reading 2: 420 W
└── Reading 3: 300 W
```

The `solar_panel_id` field links each power reading to its parent solar panel. In the database, this field is a foreign key that references `solar_panels.id`.

## Power Output and Panel Capacity

A solar panel's rated capacity and measured power output represent different values.

The `capacity_watts` field stores the panel's rated maximum output, while `output_watts` records its measured output at a specific time.

For example, a panel rated at 550 W might produce 350 W during one measurement and 420 W during another.

## Reading Timestamps

Each power reading includes a `recorded_at` timestamp that indicates when the API recorded the reading.

The API generates this timestamp when it creates the record and stores it in Coordinated Universal Time (UTC).

Timestamps allow clients to distinguish readings recorded at different times.

## Power and Energy

Power measures the rate at which a solar panel produces electricity and is expressed in watts (W).

Energy measures the amount of electricity produced or consumed over time and is commonly expressed in kilowatt-hours (kWh).

The API records measured power output in watts. It does not currently calculate energy production or electricity consumption.
