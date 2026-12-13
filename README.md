# Open Bidirectional EV Charging (V2H / V2G / V2L) Compatibility Dataset

> Machine-readable JSON, CSV & Markdown compatibility matrix tracking **27 electric vehicles** and **11 bidirectional chargers** across US, EU/Germany, UK, and Australia. Updated **2026-12-14**.

**Interactive tools:**
- [Can My EV Run My House? Interactive Compatibility Checker](https://v2hdb.com/)
- [EV Home Backup & Tesla Powerwall 3 Savings Calculator](https://v2hdb.com/calculator/) · [Regional Grid Rules](https://v2hdb.com/regions/) · [Methodology](https://v2hdb.com/methodology/)

## Bidirectional EV Compatibility Table

| EV Model | Maker | Status | Battery | Max V2H kW | Max V2L kW | Arch | Regions | Est. Hardware |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [Ford F-150 Lightning](https://v2hdb.com/vehicle/ford-f150-lightning/) | Ford | Live (Proprietary Kit) | 131 kWh | **9.6 kW** | 9.6 kW | DC-CCS | US | $5,205 ($3,895 HIS + $1,310 FCSP) |
| [Tesla Cybertruck](https://v2hdb.com/vehicle/tesla-cybertruck/) | Tesla | Live (Proprietary Kit) | 123 kWh | **11.5 kW** | 9.6 kW | AC-Onboard | US | $2,500–$3,200 (Gateway + Universal Wall Connector) |
| [Tesla Model Y (Oct 2026+ Powershare)](https://v2hdb.com/vehicle/tesla-model-y-powershare/) | Tesla | Live (Proprietary Kit) | 75 kWh | **11.5 kW** | 2.4 kW | AC-Onboard | US | $2,500–$3,200 (Gateway + Wall Connector) |
| [Tesla Model 3 (Oct 2026+ Powershare)](https://v2hdb.com/vehicle/tesla-model-3-powershare/) | Tesla | Live (Proprietary Kit) | 75 kWh | **11.5 kW** | 2.4 kW | AC-Onboard | US | $2,500–$3,200 |
| [Kia EV9](https://v2hdb.com/vehicle/kia-ev9/) | Kia | Confirmed Open V2H | 99.8 kWh | **12 kW** | 3.6 kW | DC-CCS | US/EU/UK/AU | $6,440 (Quasar 2 + PRU bundle) |
| [Chevrolet Silverado EV](https://v2hdb.com/vehicle/chevrolet-silverado-ev/) | General Motors | Live (Proprietary Kit) | 205 kWh | **9.6 kW** | 10.2 kW | DC-CCS | US | $6,299–$7,198 (GM Energy V2H Bundle) |
| [GMC Sierra EV](https://v2hdb.com/vehicle/gmc-sierra-ev/) | General Motors | Live (Proprietary Kit) | 205 kWh | **9.6 kW** | 10.2 kW | DC-CCS | US | $6,299–$7,198 |
| [Chevrolet Equinox EV](https://v2hdb.com/vehicle/chevrolet-equinox-ev/) | General Motors | Live (Proprietary Kit) | 85 kWh | **9.6 kW** | — | DC-CCS | US | $6,299–$7,198 |
| [Chevrolet Blazer EV](https://v2hdb.com/vehicle/chevrolet-blazer-ev/) | General Motors | Live (Proprietary Kit) | 85 kWh | **9.6 kW** | — | DC-CCS | US | $6,299–$7,198 |
| [Cadillac Escalade IQ](https://v2hdb.com/vehicle/cadillac-escalade-iq/) | General Motors | Live (Proprietary Kit) | 205 kWh | **9.6 kW** | 7.2 kW | DC-CCS | US | $6,299–$7,198 |
| [BMW iX3 (Neue Klasse)](https://v2hdb.com/vehicle/bmw-ix3-neue-klasse/) | BMW | Confirmed Open V2H | 108 kWh | **11 kW** | 3.7 kW | DC-CCS | EU/UK/US | €3,500–€4,800 est. (Wallbox Pro + Energy Module) |
| [Volkswagen ID.4 (77 kWh · SW 3.5+)](https://v2hdb.com/vehicle/vw-id4/) | Volkswagen | Confirmed Open V2H | 77 kWh | **10 kW** | — | DC-CCS | EU/UK | €4,500–€6,500 (DC Wallbox + HEMS) |
| [Volkswagen ID.7 (77 / 86 kWh)](https://v2hdb.com/vehicle/vw-id7/) | Volkswagen | Confirmed Open V2H | 86 kWh | **10 kW** | — | DC-CCS | EU/UK | €4,500–€6,500 |
| [Volkswagen ID. Buzz (77 / 86 kWh)](https://v2hdb.com/vehicle/vw-id-buzz/) | Volkswagen | Confirmed Open V2H | 86 kWh | **10 kW** | — | DC-CCS | EU/UK/US | €4,500–€6,500 (EU) |
| [Renault 5 E-Tech Electric](https://v2hdb.com/vehicle/renault-5-etech/) | Renault | Confirmed Open V2H | 52 kWh | **7 kW** | 3.7 kW | AC-Onboard | EU/UK | €1,500–€2,000 (AC V2G Wallbox — 3× cheaper than DC!) |
| [Volvo EX90](https://v2hdb.com/vehicle/volvo-ex90/) | Volvo | Regional Pilot / Rollout | 107 kWh | **11 kW** | 3.6 kW | DC-CCS | US/EU/UK/AU | $9,999 (dcbel Ara retail before rebates) |
| [Polestar 3](https://v2hdb.com/vehicle/polestar-3/) | Polestar | Regional Pilot / Rollout | 107 kWh | **11 kW** | 3.6 kW | DC-CCS | US/EU/UK/AU | $9,999 (dcbel Ara before CA rebates) |
| [Nissan Leaf (ZE1 CHAdeMO)](https://v2hdb.com/vehicle/nissan-leaf/) | Nissan | Confirmed Open V2H | 59 kWh | **7.4 kW** | — | CHAdeMO | US/EU/UK/AU | $4,000–$6,000 (where CHAdeMO units remain stocked) |
| [BYD Atto 3 (Blade LFP)](https://v2hdb.com/vehicle/byd-atto-3/) | BYD | Confirmed Open V2H | 60.5 kWh | **12 kW** | 2.2 kW | DC-CCS | EU/UK/AU | A$8,500–A$14,000 (SigenStor stack w/ DC module) |
| [BYD Sealion 7 (Blade LFP)](https://v2hdb.com/vehicle/byd-sealion-7/) | BYD | Confirmed Open V2H | 82.5 kWh | **12.5 kW** | 3.3 kW | DC-CCS | EU/UK/AU | A$9,000–A$14,000 (SigenStor system) |
| [Hyundai IONIQ 5](https://v2hdb.com/vehicle/hyundai-ioniq-5/) | Hyundai | V2L Outlet Only (No Whole-Home V2H) | 84 kWh | — | 3.6 kW | V2L-Only | US/EU/UK/AU | $200–$350 (V2L Adapter; $800 w/ manual transfer switch) |
| [Hyundai IONIQ 9](https://v2hdb.com/vehicle/hyundai-ioniq-9/) | Hyundai | Hardware-Ready (OTA Pending) | 110.3 kWh | **11.5 kW** | 3.6 kW | DC-NACS | US/EU/UK/AU | ~$6,440 est. (external DC BiDi + Gateway) |
| [Kia EV6](https://v2hdb.com/vehicle/kia-ev6/) | Kia | V2L Outlet Only (No Whole-Home V2H) | 84 kWh | — | 3.6 kW | V2L-Only | US/EU/UK/AU | $200–$350 V2L adapter |
| [Rivian R1S / R1T (Gen 1 & Gen 2)](https://v2hdb.com/vehicle/rivian-r1s-r1t/) | Rivian | Hardware-Ready (OTA Pending) | 141.5 kWh | **24 kW** | 1.5 kW | DC-CCS | US | TBD (official Rivian BiDi charger unreleased) |
| [Lucid Gravity](https://v2hdb.com/vehicle/lucid-gravity/) | Lucid | Hardware-Ready (OTA Pending) | 120 kWh | **19.2 kW** | 9.6 kW | AC-Onboard | US/EU | $1,200 charger (+ transfer gateway TBD) |
| [Ford Explorer EV / Capri (Europe MEB)](https://v2hdb.com/vehicle/ford-explorer-ev-eu/) | Ford | Confirmed Open V2H | 77 kWh | **10 kW** | — | DC-CCS | EU/UK | €4,500–€6,500 |
| [MG4 EV](https://v2hdb.com/vehicle/mg4-ev/) | MG Motor | V2L Outlet Only (No Whole-Home V2H) | 64 kWh | — | 2.2 kW | V2L-Only | EU/UK/AU | £120–£200 V2L cable |

## Bidirectional Chargers

| Charger | Maker | Arch | Max Discharge | Regions | Black-Start | Hardware Price |
| --- | --- | --- | --- | --- | --- | --- |
| [Wallbox Quasar 2 + Power Recovery Unit](https://v2hdb.com/charger/wallbox-quasar-2/) | Wallbox | DC | **12 kW** | US/EU/UK | Yes | $6,440 (Quasar 2 + PRU) |
| [Tesla Powershare Gateway + Wall Connector](https://v2hdb.com/charger/tesla-powershare-gateway/) | Tesla | AC | **11.5 kW** | US | Yes | $2,500–$3,200 |
| [Ford Charge Station Pro + Sunrun HIS](https://v2hdb.com/charger/ford-charge-station-pro-his/) | Ford / Sunrun | DC | **9.6 kW** | US | Yes | $5,205 ($3,895 HIS + $1,310 FCSP) |
| [GM Energy V2H Bundle (PowerShift + Enablement Kit)](https://v2hdb.com/charger/gm-energy-v2h-bundle/) | GM Energy | DC | **9.6 kW** | US | Yes | $6,299–$7,198 |
| [Sigenergy SigenStor EV DC Module (12.5 / 25 kW)](https://v2hdb.com/charger/sigenergy-sigenstor-dc/) | Sigenergy | DC | **25 kW** | AU/EU/UK | Yes | ~$4,200 module (~$9K–$14K full stack) |
| [Enphase IQ Bidirectional EV Charger](https://v2hdb.com/charger/enphase-iq-bidirectional/) | Enphase Energy | DC | **11.5 kW** | US/EU/UK | Yes | TBD (Pilot / 2027 volume ramp) |
| [dcbel Ara Home Energy Station](https://v2hdb.com/charger/dcbel-ara/) | dcbel | DC | **15.2 kW** | US | Yes | $9,999 retail (before rebates) |
| [Mobilize PowerBox Verso (AC V2G)](https://v2hdb.com/charger/mobilize-powerbox-verso/) | Mobilize / Renault | AC | **7 kW** | EU | No | ~€1,500–€2,000 |
| [BMW Wallbox Professional (DC BiDi)](https://v2hdb.com/charger/bmw-wallbox-professional/) | BMW | DC | **11 kW** | EU | No | ~€3,500–€4,500 est. |
| [ambibox 11 kW DC Bidirectional Wallbox](https://v2hdb.com/charger/ambibox-11kw-dc/) | ambibox | DC | **11 kW** | EU | No | ~€4,500–€5,500 |
| [Indra Bidirectional V2H / V2G Charger](https://v2hdb.com/charger/indra-bidi-v2g/) | Indra Renewable Technologies | DC | **7.4 kW** | UK | No | Bundled / ~£3,500–£5,000 |

## Files in This Repository
- `data/v2h_vehicles.json` — full structured JSON dataset (identical to [`https://v2hdb.com/data/catalog.json`](https://v2hdb.com/data/catalog.json))
- `data/v2h_vehicles.csv` — flat CSV ready for Pandas, DuckDB, or spreadsheets
