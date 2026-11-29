# NadirAudit: satellite checks of battery-mineral supply declarations

**We compare what mining suppliers declare with what Copernicus satellites actually see.**

![Mandiodo, Indonesia: mining activity 2021–2024](timelapse.gif)

*Mandiodo, North Konawe, Indonesia, 2021–2024. Orange: new pits our system detected inside the concession from Sentinel-2 and Sentinel-1. Red number: the area opened above the 40-hectare permit declared for 2022.*

## What it does

- **Input:** a supplier declaration with the concession, the period, and the tonnes mined or the hectares permitted, as in EU Battery Regulation due-diligence documentation.
- **Measurement:** mining activity quarter by quarter from open Copernicus data. Sentinel-2 maps new pits; Sentinel-1 radar adds what clouds hide.
- **Output:** a verdict for every declaration, regional red flags (mining outside concessions, quotas without digging) and an audit-ready evidence record with scene IDs and checksums.

## Real-case replay: Mandiodo, 2021–2024

We replayed a real nickel case on real satellite data, using only the declarations that were public at the time.

| | |
| --- | --- |
| Area permitted for 2022 | 40 ha |
| New pits opened in 2022 (detected) | 197.4 ha, 4.9 × the permit |
| Verdict | Permitted area exceeded |

The activity curve peaks in 2022 and drops to almost zero after the ministry halted mining in August 2023. The system did not know that date.

**Limits.** Satellites see digging, not ore grade. Flags are discrepancies to clarify with the supplier, not proof of an offence. The declarations were reconstructed from public reports.

## Team and contact

| Name | Role | Contact |
| --- | --- | --- |
| Jakub Smaga | Remote sensing machine learning engineer | jakub.smaga04@gmail.com · https://www.linkedin.com/in/jakub-smaga-33b9812b0/ |
| Jan Szwedo | Business Lead | jan.1szwedo@gmail.com · https://www.linkedin.com/in/jan-szwedo-503324451/ |
| Aleksandra Chraboł | Project Lead | aleksandra_chrabol@icloud.com · https://www.linkedin.com/in/aleksandra-chrabo%C5%82/ |

The source code is not public. Get in touch for a demo or access.

## Built at

12th CASSINI Hackathon: EU Space for Peace and Resilience, challenge "Countering transnational crime and terrorism with space data", November 2026.

## Data

Contains modified Copernicus Sentinel data 2021–2024, accessed through Microsoft Planetary Computer. Concession boundaries: ESDM via Global Forest Watch. Concession attributes: Mighty Earth.
