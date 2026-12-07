# US Goldman Sachs Custodied RIA Wealth Advisers CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Registered Investment Adviser and Wealth v2 Directory** (24,177 total rows across US SEC registered investment adviser and wealth management lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US Goldman Sachs Custodied RIA Wealth Advisers"
```

## Sample Schema

Columns: `adviser`, `crd_number`, `city`, `state_name`, `aum_display`, `accounts`, `employees`, `client_types`, `fee_structure`, `service_provider`, `website`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-ria-wealth-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
