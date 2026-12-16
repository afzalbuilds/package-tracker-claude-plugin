# Package Tracker: DHL, FedEx, UPS, USPS & 17TRACK inside Claude

Track packages without leaving Claude. Paste one tracking number or a whole list, and the plugin returns the current status, estimated delivery, last scan and full checkpoint history for **DHL, FedEx, UPS, Aramex, Amazon Shipping, GOFO, SPX Express, ten Pakistani couriers (TCS, Leopards, M&P and others) and more than 1,000 other carriers through 17TRACK** (USPS, China Post, YunExpress, Cainiao, 4PX, Yanwen, Royal Mail, Australia Post and others). It also tracks **Maersk ocean containers** by container, bill of lading or booking number, and finds **USPS, UPS and FedEx locations** near a US ZIP code.

It works in Claude chat, in Cowork and in Claude Code. There are no carrier developer accounts to apply for and no API keys to paste. Lookups run as pay-per-record Apify Actors on your own Apify account, and you are only charged for records that come back with data.

## What you can ask

- "Track 1Z999AA10123456784 and 794644790138."
- "Where is my package? The number is 7777777770."
- "Here are 60 tracking numbers from my Shopify export. Which ones are late?"
- "Track this AliExpress order: YT2534100012345678."
- "Track TBA335250058574, it shipped with Amazon from a Shopify store."
- "Check these 300 SPX numbers from my Shopee shop and list the failed deliveries."
- "Where is container MSKU0078257 and when does it arrive?"
- "Track Aramex shipment 49865284416."
- "Track these Leopards and TCS parcels and tell me which ones were returned."
- "Check these Aramex Australia labels and list the ones not delivered yet."
- "Give me the full scan history for this FedEx package."
- "Find the five nearest UPS drop-off points to ZIP 60601."
- "What will it cost to track 200 DHL numbers?"
- "Draft a reply to this customer whose FedEx parcel shows a delivery exception."

Claude detects the carrier from the number format, picks the right tracker, waits for the result and shows a table. Numbers the carrier cannot find are listed with the reason instead of being dropped.

## Carriers covered

| Carrier | Tracker used | Numbers per run | What you get |
|---|---|---|---|
| DHL Express, DHL Parcel, DHL eCommerce, DHL Global Forwarding | DHL Package Tracking Scraper | 10 | status, product, ETA, origin, destination, current location, full checkpoint list |
| FedEx (Ground, Express, Home Delivery, SmartPost, door tags) | FedEx Package Tracking Scraper | 30 | status, service, ship date, delivery date, origin, destination, scan events |
| UPS (1Z numbers, InfoNotice) | UPS Package Tracking Scraper | 25 | status, ship date, service, destination, estimated delivery, dated scan history, delivered-to and received-by |
| FedEx International Connect (`KOT…`, `PRO…`), USPS direct from usps.com as a fallback | Multi-Carrier Package Tracking | 25 | normalized status, origin, destination, scan events |
| Amazon Shipping and Amazon Multi-Channel Fulfillment (TBA, TBC, TBM, UK numbers) | Amazon Shipping Tracking Scraper | 200 | status, expected and actual delivery time, shipper, last-mile carrier, last location, scan history (45 days) |
| GOFO and GOFO Express (formerly Cirro) | GOFO Tracking Scraper | 1,000 | status, delivery time, estimated delivery, transit days, last scan, full scan history |
| SPX Express / Shopee Express (Philippines, Malaysia, Indonesia, Vietnam, Singapore, Brazil) | SPX Tracking Scraper | 500 | status, delivery time, transit days, failed-attempt count and reason, hub events in English |
| Maersk containers, bills of lading and bookings | Maersk Container Tracking | 100 | latest event, vessel and voyage, next planned event, route, arrival date (ETA), every container on a B/L |
| Aramex shipments (AWB numbers) outside Australia and New Zealand | Aramex Tracking Scraper | 1,000 | status, delivery time, last scan, origin and destination, pieces and weight, full scan history |
| Aramex Australia and Aramex New Zealand labels (formerly Fastway) | Aramex Australia & NZ Tracking Scraper | 1,000 | status, delivery time, depots, Aramex's delivery estimate, calling cards, full scan history |
| TCS, Leopards, M&P, Trax, Blue-Ex, PostEx, Call Courier, Pakistan Post, DEX (Daraz), Speedaf | Pakistan Courier Tracking | 500 | courier, status, delivery time, origin and destination, scan history in Pakistan time |
| USPS, China Post, YunExpress, Cainiao, 4PX, Yanwen, Royal Mail, La Poste, Correos, PostNL, Australia Post, Canada Post, Japan Post, J&T and 1,000+ more | 17TRACK Package Tracking Scraper | 10 | status, lifecycle category, carriers on the route, origin and destination country, ETA, checkpoints, in 9 languages |

The plugin also includes a location finder: Shipping Location Finder lists USPS, UPS and FedEx counters and drop-off points near a five-digit US ZIP code, with address, distance, hours and the carrier's page (up to 200 locations per search).

Not supported: orders bought on Amazon itself (Amazon shows those only in Your Orders after sign-in; the Amazon tracker covers Amazon Shipping and Multi-Channel Fulfillment parcels sent by other stores), SPX Thailand and Taiwan, Daewoo FastEx and other Pakistani couriers not listed above, carrier locations outside the United States, ocean carriers other than Maersk, proof-of-delivery images and signatures, label creation, rates, pickups and claims.

## How to set it up

1. Install the plugin from the Claude directory (claude.ai > Customize > Plugins) or in Claude Code with `claude plugin install trackbuddy-parcel-tracker@imzlab` after adding the marketplace `afzalbuilds/package-tracker-claude-plugin`.
2. Open the plugin's **Connectors** tab and connect the **package-tracking** server. It is Apify's official MCP server (`mcp.apify.com`) limited to the plugin's 13 Actors (twelve trackers and the location finder), so a browser window opens for you to sign in or create a free Apify account. Free accounts include monthly usage credit, so you can try the tracker without adding a card. Claude may note that the server is not a separately registered directory connector; that is expected, because it is Apify's hosted server rather than one Imzlab runs.
3. Ask Claude to track a number.

Upgrading from 1.0: version 1.1 adds four trackers to the connector. Later versions add the Aramex and Pakistan trackers and the location finder. If Claude says a tracker is missing, disconnect and reconnect **package-tracking** in the Connectors tab.

In Claude Code, `/mcp` shows the connection state and `/trackbuddy-parcel-tracker:track <numbers>` runs a lookup directly.

## n8n workflow templates

Two ready-made n8n workflows use the same tracking Actors: a form that tracks one package, and a daily Google Sheets check that emails delivery exceptions. Import the JSON files from the [n8n folder](https://github.com/afzalbuilds/trackbuddy-parcel-tracker/blob/main/n8n/README.md); they need the Apify node for n8n and your own Apify account.

## Pricing

The plugin itself is free. Each tracked record is billed by Apify on your account at the Actor's pay-per-event price. Prices below are the Apify Store prices on the FREE tier as of 2026-12-11. Paid Apify plans get a discount, and blocked or not-found numbers are never charged as records.

| Tracker | Per tracked record | Per run start | 10 records cost |
|---|---|---|---|
| DHL | USD 0.020 | USD 0.00005 | USD 0.20 |
| FedEx | USD 0.020 | USD 0.005 | USD 0.205 |
| UPS | USD 0.030 | USD 0.005 | USD 0.305 |
| 17TRACK (USPS, China Post, YunExpress and others) | USD 0.039 | USD 0.005 | USD 0.395 |
| Multi-carrier (FedEx International Connect, USPS fallback) | USD 0.040 | USD 0.005 | USD 0.405 |
| Amazon Shipping | USD 0.015 | USD 0.005 | USD 0.155 |
| GOFO | USD 0.010 | USD 0.005 | USD 0.105 |
| SPX Express | USD 0.005 | USD 0.005 | USD 0.055 |
| Maersk containers | USD 0.008 | USD 0.005 | USD 0.085 |
| Aramex | USD 0.010 | USD 0.005 | USD 0.105 |
| Aramex Australia and New Zealand | USD 0.010 | USD 0.005 | USD 0.105 |
| Pakistan couriers (TCS, Leopards, M&P and others) | USD 0.003 | USD 0.005 | USD 0.035 |
| Shipping locations (USPS, UPS, FedEx near a US ZIP code) | USD 0.065442 per location | USD 0.006251 | USD 0.66 |

Before any batch over 10 numbers, Claude tells you the estimated cost and asks before running. Ask "what will it cost to track these" to get an estimate without running anything. A location search is priced per location returned, so Claude asks for five locations unless you want more. Before the first location search in a chat, Claude tells you it runs the plugin author's paid Actor on your Apify account, gives the estimate (about USD 0.33 for five locations) and waits for your yes; asking "where is the nearest post office" does not start a paid search on its own.

## Data and privacy

- Tracking numbers and ZIP codes you give Claude are sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actor queries the carrier's public tracking or location page.
- Results are stored in your Apify account's datasets for your plan's retention period, where you can download them as CSV, Excel or JSON. The plugin stores nothing itself and sends nothing to any other service.
- Tracking records can include delivery addresses and recipient names shown on the carrier's public page. Treat them as personal data.
- You authorize Apify through OAuth in the plugin's Connectors tab. The plugin itself holds no Apify account details.
- Full policy: https://imzlab.com/privacy#package-tracker. Terms: https://imzlab.com/terms#package-tracker. Support: https://imzlab.com/support#package-tracker

## Frequently asked questions

**Do I need a FedEx, UPS or DHL developer account?** No. The trackers read the same public tracking pages you would open in a browser, and the plugin never asks for carrier API keys.

**How many numbers can I track at once?** Per run: 10 for DHL and 17TRACK, 25 for UPS and the multi-carrier tracker, 30 for FedEx, 100 for Maersk, 200 for Amazon Shipping, 500 for SPX Express and the Pakistan couriers, and 1,000 for GOFO and both Aramex trackers. Claude splits longer lists into several runs automatically and merges the results.

**What happens with a number that is not found?** It costs nothing as a record and appears in the results table with the carrier's message, for example "no tracking information" or "label created, not yet scanned". New labels can take 24 to 48 hours to show scans.

**Can I track USPS?** Yes, through 17TRACK, which aggregates USPS. If 17TRACK cannot read a number, Claude can retry it on the multi-carrier tracker, which reads USPS's own page on a best-effort basis.

**Can I track an Amazon package?** Yes, when it was shipped with Amazon Shipping or Amazon Multi-Channel Fulfillment by another store (TBA numbers in the US, UK numbers in the United Kingdom). Amazon keeps scan history for 45 days. Orders you placed on Amazon itself are only visible in Your Orders, so those come back as not found, at no charge.

**Can I track a Shopee order?** Yes, if it ships with SPX Express in the Philippines, Malaysia, Indonesia, Vietnam, Singapore or Brazil. Use the SPX tracking number with its country prefix (for example `SPXID…` or `PH…`), not the Shopee order ID.

**Can I track Aramex?** Yes. Aramex shipment (AWB) numbers, usually 10 or 11 digits, go to the Aramex tracker. Aramex Australia and Aramex New Zealand labels (`MP…`, `MS…`, `MX…`, and older Fastway labels) are tracked on separate sites and go to the Aramex Australia & NZ tracker. Tell Claude the carrier when a number is only digits, because DHL uses 10-digit numbers too.

**Can I track TCS, Leopards or Pakistan Post?** Yes, together with M&P, Trax, Blue-Ex, PostEx, Call Courier, DEX (Daraz Express) and Speedaf. Give the consignment (CN) number and name the courier or say it is a Pakistani parcel; the tracker then works out the courier from the number. TCS and PostEx remove parcels from public tracking some months after delivery, so older numbers come back as not found, at no charge.

**Can it find a post office or drop-off point near me?** Yes, in the United States. Give a five-digit ZIP code and Claude lists the nearest USPS, UPS or FedEx locations with address, distance, hours and a link to the carrier's page. Each location returned costs about USD 0.065, so Claude returns five unless you ask for more, and it shows the cost and waits for your yes before the first search. The carriers' own location finders on their websites are free. FedEx rows carry no opening hours, and holiday closures are not included.

**Can I track a shipping container?** Yes, for cargo carried by Maersk: give the container number (4 letters and 7 digits), the bill of lading number or the booking number. You get the latest event, the vessel, the next planned move and the estimated arrival date. Other ocean lines are not covered.

**Can it track AliExpress, Temu or Shein orders?** Yes. Those parcels travel on carriers such as YunExpress, Cainiao, 4PX, Yanwen and China Post, all covered by 17TRACK. Use the tracking number from the order page, not the order number.

**Is this an official carrier tool?** No. This plugin and the Actors are independent and not affiliated with DHL, FedEx, UPS, USPS, Amazon, GOFO, SPX Express, Shopee, Maersk, Aramex, 17TRACK or any of the Pakistani couriers. Status wording comes from the carriers.

**Can I schedule a daily check?** In Claude Code or Cowork, ask the tracking auditor agent to run your list and report exceptions. For unattended schedules, create an Apify schedule for the Actor in Apify Console.

## Skills and commands in this plugin

- **track-package**: single or mixed-carrier lookups with automatic carrier detection.
- **track-container**: Maersk containers, bills of lading and bookings, with vessel, next planned event and arrival date.
- **bulk-tracking-report**: paste a list or a CSV column, get a status table, exceptions first, plus a downloadable CSV.
- **delivery-exceptions**: triage delayed, failed, returned and held shipments and draft customer replies.
- **find-shipping-location**: USPS, UPS and FedEx counters and drop-off points near a US ZIP code, with address, distance and hours.
- **tracking-cost-estimate**: estimate the Apify cost of a batch before running it.
- **/trackbuddy-parcel-tracker:track** and **/trackbuddy-parcel-tracker:track-report** commands (Claude Code and Cowork).
- **tracking-auditor** agent (Claude Code and Cowork): runs a list and writes an exceptions report.

## Source and support

Source: https://github.com/afzalbuilds/package-tracker-claude-plugin. Changes in each version: [CHANGELOG.md](CHANGELOG.md). Issues and feature requests: https://github.com/afzalbuilds/package-tracker-claude-plugin/issues. The Actors are published on Apify Store by Imzlab Technologies under the `muhammadafzal` account.

Using another AI agent (Codex, Gemini CLI, Copilot, Grok, Cursor, Hermes Agent, OpenCode)? The same skills are packaged for those apps at https://github.com/afzalbuilds/trackbuddy-parcel-tracker.

Last verified: 2026-12-11 for Actor prices, limits and fields, against the live Apify listings. Live lookups in Claude were last tested on 2026-11-17; `claude plugin validate` passes on Claude Code 2.1.341.
