# Gas Turbine Models

A reference dataset of gas turbine generators and mechanical-drive turbines, with ISO-rated power and heat rate figures collected from OEM public sources.

## Data

[`data/gas_turbine_models.csv`](data/gas_turbine_models.csv) contains one row per turbine model.

| Column | Description |
| --- | --- |
| `Manufacturer` | OEM name (e.g. Siemens Energy, GE Vernova, Rolls-Royce) |
| `Model` | Model/family designation |
| `ISO Power (MW)` / `ISO Power (kW)` | Rated ISO output power, in megawatts and kilowatts |
| `ISO Heat Rate (kJ/kWh)` / `ISO Heat Rate (Btu/kWh)` | Rated ISO heat rate, in metric and imperial units |
| `Heat Rate Basis (LHV/HHV)` | Whether the heat rate is reported on a Lower or Higher Heating Value basis |
| `Application` | Typical use case (Power Generation, Mechanical Drive, Aeroderivative, etc.) |
| `Source URL` | Link to the OEM page the figures were sourced from |
| `Notes` | Additional context, caveats, or variant-specific detail |

Some fields are left blank or given as ranges where the OEM only publishes configuration-specific or combined-cycle figures — see the `Notes` column and `Source URL` for details in those cases.

## Sources

All figures are drawn from publicly available OEM product pages and datasheets. Always verify against the current OEM documentation before using these values for engineering or procurement decisions.
