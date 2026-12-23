# Flight Search API Returns Zero Offers. Is the Search Actually Complete?

An empty list isn't a search status. It can mean the search finished with no compatible offers, the suppliers haven't finished responding, or the request failed. If all three paths render “No flights found,” the UI hides whether the traveler should wait, retry, or change their search.

| Observation | What the integration should treat it as |
| --- | --- |
| Search completed for the requested route and dates, with no compatible offers | A valid empty result for that search. Not proof that all flights are sold out. |
| Search is still running and no offers have arrived | Pending. Keep the search open according to the provider's polling contract. |
| Supplier endpoint returns HTTP 503 | A transport or endpoint failure, not a valid empty result. |
| Search completes, but the response doesn't match the requested scope | A query-scope mismatch. Don't use that response to answer the original search. |

This distinction matters with real integrations. [Skyscanner's Flights Live Prices API](https://developers.skyscanner.net/docs/flights-live-prices/overview) can return an incomplete subset first and populate it through polling. [Duffel's test environment](https://duffel.com/docs/api/overview/test-your-integration) offers a dedicated “No Flights” scenario. Those are examples of different provider behaviors, not interchangeable status contracts.

## Run the offline example

Download `PFR_Vol1_Supplier_Acceptance_v1.0.3.zip` from the [current free evaluation release](https://github.com/autonomous-research-lab/flight-offer-integration-qa/releases/tag/v1.0.3-evaluation). Extract it, open the extracted directory, and run:

```sh
python3 -B acquisition_lab/benchmark_failure_triage.py
```

No API key or supplier connection is needed. The script prints 11 distinct classifications from synthetic inputs. Among them you'll see `observed_zero_compatible_at_scope`, `incomplete`, `transport_or_endpoint`, and `query_scope`. The script demonstrates the classification on built-in synthetic fixtures; it doesn't evaluate any provider or connect to your own integration.

To turn this into an acceptance test for your adapter, record search completion, request scope, transport outcome, and the count of compatible offers separately. Then run these four conditions through the same decision path and verify that only the first leads to a definitive empty-result message.

If your integration handles one of these cases differently, which provider behavior changes the expected result?
