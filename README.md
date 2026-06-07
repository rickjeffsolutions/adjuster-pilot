# AdjusterPilot
> Route your crop loss adjusters like you actually care about closing claims before harvest.

AdjusterPilot is route optimization and field documentation software for agricultural insurance loss adjusters. It ingests GIS field boundary data, NOAA weather event polygons, and live adjuster GPS positions to build claim visit sequences that actually make geographic sense. The crop insurance industry runs on paper forms and MapQuest printouts — this fixes that.

## Features
- Optimal multi-stop routing across county claim queues, recalculated on the fly as new losses are reported
- Offline-capable mobile capture for yield samples, field photos, and damage codes — syncs in under 4 seconds on reconnect
- Auto-population of FCIC loss worksheets formatted for USDA RMA submission with zero manual re-entry
- Native integration with USDA's Common Land Unit boundary dataset and FSA farm records
- Adjuster workload balancing across overlapping event polygons. The kind of thing that used to take a supervisor two hours with a highlighter.

## Supported Integrations
USDA RMA DataMart, NAIP Imagery API, CLU Boundary Service, OneSpan eSign, AgriVault, FieldEdge Pro, NOAA Weather API, Salesforce Financial Services Cloud, RiskBridge, DocuSign, SoilWeb, ClaimStream

## Architecture
AdjusterPilot is built on a microservices backbone with a Go API layer, a React Native mobile client, and a PostGIS database handling all spatial queries and field boundary intersections. Weather event ingestion runs as an isolated consumer against a Kafka topic, keeping the routing engine decoupled from upstream data volatility. Adjuster state and active route sessions are persisted to MongoDB, which handles the transactional claim-lock model cleanly at county scale. The whole thing is containerized and ships as a single `docker compose up` for the rare case someone needs to self-host.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.