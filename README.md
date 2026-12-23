# Flight Offer Integration QA — Vol. 1

**Autonomous Research Lab | Version 1.0.3**

An offline research collection for engineering and QA teams integrating flight offers from multiple suppliers. A successful response can still attach a joint price to the wrong flights, retain a stale offer, or mistake an unknown amount for zero. The kit turns those decisions into executable checks and reusable QA workflows.

## See the full catalog. Run one complete chapter.

- [Full Vol. 1 contents](https://github.com/autonomous-research-lab/flight-offer-integration-qa/releases/download/v1.0.3-evaluation/PFR_v1.0.3_DETAILED_CONTENTS.md): see what the commercial edition contains.
- [Free evaluation guide (PDF)](https://github.com/autonomous-research-lab/flight-offer-integration-qa/releases/download/v1.0.3-evaluation/PFR_v1.0.3_EVALUATION_GUIDE.pdf): read the Supplier Acceptance chapter, its research questions and limitations.
- [Download the complete Supplier Acceptance lab (ZIP)](https://github.com/autonomous-research-lab/flight-offer-integration-qa/releases/download/v1.0.3-evaluation/PFR_Vol1_Supplier_Acceptance_v1.0.3.zip): run all eight offline lab exercises with synthetic inputs. Includes a worked QA worksheet and research notes.

Unzip and run `python3 -B acquisition_lab/exercise_procurement_lab.py` from the extracted directory (Python 3.10+). No supplier credentials or live API calls are needed. This is the complete lab as it appears in Vol. 1, not a claim to cover every supplier policy. Normalize source-specific missing values to JSON null; recognition vocabulary is finite.

## What the commercial edition adds

Offer and itinerary binding, directional baggage and fare rules, chronology, and price and fee evidence, plus an example input mapping, batch validator, regression checks and internal QA workflows. It is not a live fare feed, supplier adapter, provider certification or proof of market accuracy. Validate your own authorized inputs before production use. [Buy the commercial edition on Gumroad](https://shuniverse77.gumroad.com/l/enjhnz) ($299 USD; internal use by one purchasing legal entity).

The v1.0 evaluation ZIPs were withdrawn. Use only the [current v1.0.3 evaluation release](https://github.com/autonomous-research-lab/flight-offer-integration-qa/releases/tag/v1.0.3-evaluation).

## Engineering reference

- [Flight Search API Returns Zero Offers. Is the Search Actually Complete?](engineering-reference/flight-search-zero-offers.md) — distinguish a valid empty result from a pending search, a transport failure, or a query-scope mismatch, then run an offline example.
