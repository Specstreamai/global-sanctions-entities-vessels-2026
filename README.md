[![SpecStream DA](https://api.specstream.ai/v1/badge/authority?domain=specstream.ai)](https://specstream.ai/tools/backlink-checker)

# Global sanctions entities, vessels and aircraft, 2026
SpecStream, the live web data engine.
10,000 sanctions listings of companies, organizations, ships and aircraft from the three registers compliance teams screen first: the US OFAC SDN and Consolidated lists, the EU Consolidated Financial Sanctions List and the UK Sanctions List. Each row has the authority, list, reference ID, UN ID, name, type, sanctions program or regime, country, and for ships and aircraft the IMO number, MMSI, call sign, flag, vessel type, gross tonnage, tail number, aircraft model and serial number, with the designation date and the official source. No individual is listed: every row is a company, organization, vessel or aircraft by the register's own type. KYB, AML, trade finance, freight, marine insurance and export control teams use it to screen counterparties and ships.
## In numbers
| | |
|---|---|
| Listings | 10,000 (9,471 distinct names) |
| Entities | 7,394 (OFAC 4,587, EU 1,247, UK 1,560) |
| Vessels | 2,264 (OFAC 1,570, UK 694) |
| Aircraft | 342 (OFAC) |
| Vessels with an IMO number | 1,619 (71.5%) |
| Listed in 2026 | 1,726 (OFAC 1,018; UK 523; EU 185) |
| Newest designation | 2026-12-02 |
## What the data shows
* Entities by country: Russia 2,722; China 806; United Arab Emirates 578; Iran 571; Mexico 216; Turkey 180.
* The leading OFAC programs: RUSSIA-EO14024 2,946; IRAN-EO13902 947; SDGT 794; IFSR 590; NPWMD 380.
* OFAC sanctioned ships are mostly Crude Oil Tanker 443; General Cargo 182; Fishing Vessel 159; LPG Tanker 92. Leading flags: Panama 276; Russia 243; Iran 192; China 158; North Korea 73.
* 1,619 ships carry an IMO number and 838 an MMSI; 21 IMO numbers are listed by more than one authority.
* Sanctioned aircraft by model: IL-76 33; AN-124 16; TU-154 16; ERJ190 16; 292 carry a manufacturer serial number.
* 1,726 listings were designated in 2026, the newest on 2026-12-02.
## Columns
| Column | What it holds |
|---|---|
| authority, list | OFAC, EU or UK, and the list (SDN, Non SDN, EU consolidated, UK Sanctions List) |
| reference_id, un_id | The authority's reference ID (OFAC ID, EU or UK reference) and the UN ID where given |
| name, type | Listed name and type: entity, vessel or aircraft |
| program | OFAC program tags, or the EU or UK regime |
| country | Country of address (entities) or countries named by the register |
| flag, vessel_or_aircraft_type, imo, mmsi, call_sign, gross_registered_tonnage | Ship identifiers (OFAC fields; IMO also read from EU and UK names) |
| tail_number, aircraft_model, aircraft_msn, aircraft_built | Aircraft identifiers (OFAC) |
| business_activity, target_type | OFAC business activity and target type where given |
| designated, source | Designation or listing date, and the official list |
## Screening, monitoring and API
* Free OFAC, EU and UK name check: https://specstream.ai/tools/ofac-sanctions-checker
* Sanctions Monitor: every new entity, vessel and aircraft designated on OFAC, the EU or the UK list, each with its reference ID and official link. One authority $199/mo, all three $499/mo: https://specstream.ai/sanctions-monitor
* Screen one name by API with no account: `POST https://api.specstream.ai/v1/x402/sanctions-screen`, $0.05 a screen paid in USDC over x402.
* Full lists, refreshed from the registers: https://specstream.ai/data/sanctions and https://specstream.ai/data/global-sanctions. New accounts get $2 of API credit, no card: https://specstream.ai/signup
## Sources and license
OFAC SDN and Consolidated lists as of November 23, 2026 (US Treasury, a US government work), the EU Consolidated Financial Sanctions List of November 27, 2026 and the UK Sanctions List of December 2, 2026 (FCDO, Open Government Licence v3.0). Of the 15,172 non individual listings (11,671 OFAC, 3,501 EU and UK), this file keeps every vessel and aircraft listing and every EU and UK entity listing, then the 4,587 OFAC entities listed most recently. Individuals, remarks text, addresses, emails and phones are left out. This dataset is released under CC BY 4.0: credit SpecStream (https://specstream.ai).

Also on Hugging Face: https://huggingface.co/datasets/SpecStreamAI/global-sanctions-entities-vessels-2026 and Kaggle: https://www.kaggle.com/datasets/specstream/global-sanctions-entities-vessels-2026

## Related data and plans

* Vendor due diligence: [DORA Register of Information template](https://specstream.ai/dora-register-of-information-template), [EU AI Act vendor inventory](https://specstream.ai/eu-ai-act-vendor-inventory) and the [Subprocessor Monitor](https://specstream.ai/subprocessor-monitor)
* Open samples with DOIs: [SaaS AI subprocessors and trust center graph 2026](https://zenodo.org/records/24809746) and [SaaS tech churn and vendor switching signals 2026](https://zenodo.org/records/24810779)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)
