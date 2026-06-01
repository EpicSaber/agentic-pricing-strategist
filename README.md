[Agentic Pricing Strategist](https://apify.com/samiullah07/agentic-pricing-strategist?fpr=data)

You can view the data in the Apify dataset UI or fetch it via API.

## Requirements and setup

1. **APIFY_TOKEN with permissions**

- The actor requires `APIFY_TOKEN` to be set in **Settings → Environment variables**.
- The token must have permission to run the underlying scraping actor (e.g. `apify.amazon-product-scraper`) and to write to datasets.
2. **Input schema**

- The actor uses an input schema to validate fields like `platforms`, `products`, and `currency`.
- In the Apify UI, the input form is generated automatically from `.actor/input_schema.json`.
3. **Dataset schema**

- The dataset schema defines fields: `platform`, `currency`, `pricing_strategy`, `report`, `pdf_key`.
- Validation ensures that each dataset item matches this structure.

## Typical use cases

- Testing new prices before a major campaign or seasonal sale.
- Monitoring competitor price moves and getting suggested responses.
- Generating PDF pricing reports for stakeholders or clients.
- Running scheduled pricing reviews for a catalogue of products.

## Limitations and notes

- The quality of recommendations depends on the quality and stability of the source product pages and the upstream scraping actor.
- Some sites may block scraping; in such cases, fields in the `report` may be incomplete.
- The actor does not automatically update prices on marketplaces; it focuses on analysis and recommendations. You can wire the output into your own repricing or listing tools if needed.

## Development

- The workflow graph is implemented with **LangGraph**.
- Nodes:

- `collection_agent` – calls the scraping actor and collects raw data.
- `analysis_agent` – performs AI analysis and pricing strategy.
- `reporting_agent` – builds the final `report` and optional PDF.

To run locally: