# Autonomous Research Lab

## Flight Offer Integration QA · v1.0

An offline QA kit for travel engineering teams that compare flight offers from multiple suppliers. It checks whether two offers can be compared or should be held because their prices or fare conditions do not refer to the same itinerary and evidence.

### What the kit catches

In one synthetic case, two round-trip offers still show a JPY 3,500 display-price gap after the return-leg baggage evidence is removed. The kit holds the comparison for missing baggage evidence and does not report a payable-price difference. The example is invented to demonstrate a QA check, not to report a supplier incident.

### Evaluation and commercial editions

The free evaluation includes five offline Python checks with synthetic fixtures. It does not require a supplier account, API credentials, or network access. The commercial edition adds an editable buyer-input mapping example, a batch validator, regression checks, and acceptance worksheets. It is for internal use by one purchasing legal entity, not client redistribution or resale.

The kit is not a live flight inventory feed, a supplier adapter, or a guarantee of fare accuracy. Teams map their own authorized inputs and validate their own integrations.

[Download the free v1.0 evaluation ZIP](https://github.com/shunm1990-cell/flight-offer-integration-qa/releases/download/v1.0-evaluation/PFR_Offer_Integration_QA_V1_0_Evaluation.zip). Unzip it and run `python -B synthetic_cases/replay.py` from the extracted package directory (Python 3.10+).

The commercial edition is not yet available for purchase.
