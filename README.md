# Add a cost preflight to an AI API client

<!-- adc-guide-date=2026-12-26 -->

Suppose a worker is about to start a paid generation job. Before dispatch, it needs to know whether the estimated price fits the job's remaining budget. This guide, adapted from Ace Data Cloud, builds a conservative check for one fixed-price request. It does not send the business request or treat an estimate as a final charge.

## 1. Create a preflight script

You need Python 3.9+ and a terminal. No packages or API key are required. Save this block as `preflight.py`. The offline endpoint and its 2.5-Credit price are fixture data, not a real quote.

```python
from decimal import Decimal
import json
import sys
from urllib.request import urlopen

CATALOG = "https://platform.acedata.cloud/api/v1/services/shorturl"
FIXTURE = {"unit": "Credit", "apis": [
    {"method": "POST", "path": "/demo/jobs", "stage": "Production",
     "cost": [{"conditions": {}, "consumption": Decimal("2.5"), "reservation": 0}]}
]}


def estimate(service, path):
    if service["unit"] != "Credit":
        raise ValueError("unexpected unit")
    matches = [a for a in service["apis"]
               if (a["method"], a["path"]) == ("POST", path)]
    if len(matches) != 1 or matches[0]["stage"] != "Production":
        raise ValueError("expected a unique Production endpoint")
    rule, = matches[0]["cost"]
    if (set(rule) != {"conditions", "consumption", "reservation"}
            or rule["conditions"] != {} or type(rule["reservation"]) not in (int, Decimal)
            or rule["reservation"] != 0):
        raise ValueError("unsupported conditional or reservation rule")
    value = rule["consumption"]
    if type(value) not in (int, Decimal):
        raise ValueError("unsupported consumption expression")
    price = Decimal(value)
    if not price.is_finite() or price < 0:
        raise ValueError("invalid estimate")
    return price


def main():
    try:
        budget = Decimal(sys.argv[1])
        if not budget.is_finite() or budget < 0:
            raise ValueError("budget must be finite and non-negative")
        if sys.argv[2:] == ["--live"]:
            with urlopen(CATALOG, timeout=10) as response:
                snapshot = json.load(response, parse_float=Decimal)
            price = estimate(snapshot, "/shorturl")
        elif not sys.argv[2:]:
            price = estimate(FIXTURE, "/demo/jobs")
        else:
            raise ValueError("usage: python preflight.py BUDGET [--live]")
    except (ValueError, KeyError, TypeError, IndexError, ArithmeticError, OSError) as exc:
        print(f"ESTIMATE_UNAVAILABLE: {exc}")
        return 2
    allowed = price <= budget
    print(f"{'ALLOW' if allowed else 'BLOCK'}: {price} Credit (budget: {budget})")
    return 0 if allowed else 1


if __name__ == "__main__":
    raise SystemExit(main())
```

## 2. Exercise the budget decision offline

```sh
python preflight.py 3   # ALLOW: 2.5 Credit (budget: 3)
python preflight.py 2   # BLOCK: 2.5 Credit (budget: 2)
```

Exit codes are `0` for allow, `1` for over budget, and `2` for unavailable. To test the last case, change the fixture's empty `conditions` to `{"model": "example"}`. The same run should now report `ESTIMATE_UNAVAILABLE` instead of assuming the job costs nothing.

## 3. Read a real catalog entry without calling a business API

Run `python preflight.py 1 --live`. This makes a public GET to the ShortURL service catalog and inspects the entry for `POST /shorturl`; it never sends that POST. If the catalog still reports one supported zero-Credit rule, expect `ALLOW: 0 Credit (budget: 1)`. A changed rule may result in a different estimate or an unavailable decision.

## 4. Integrate before dispatch

1. Normalize the request using the documented defaults, then pass that same payload to the request builder. This demo rejects all conditional rules. Before supporting model, duration, or output-count pricing, implement only the documented conditions you need and test ambiguous matches and defaults.
2. Keep the pricing calculation separate from authorization. If workers share a budget, hold the estimate atomically in your own budget store before dispatch so two workers cannot spend the same remaining balance. That hold is separate from the catalog's `reservation` field.
3. Log a decision ID, the endpoint, the price-relevant fields, the rule, and its retrieval time. Keep secrets and user payloads out of logs. Match the decision to the completed usage record and account for the recorded charge, not the estimate.

| Failure | What to do |
| --- | --- |
| Catalog times out or returns an HTTP error | Treat the estimate as unavailable. If you add a cache, define a maximum age rather than reusing old prices indefinitely. |
| No unique endpoint, multiple rules, an expression, or a nonzero reservation | Block or require explicit review; do not pick the first or cheapest rule. |
| Actual usage differs from the estimate | Compare sent defaults, output count, and pricing freshness; reconcile against the completed usage record. |

## Sources

- Ace Data Cloud: [How to Estimate AI API Cost Before You Send a Request](https://platform.acedata.cloud/blog/estimate-ai-api-cost-before-request?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=api_cost_preflight_readme_source_blog)
- Ace Data Cloud documentation: [Platform service details](https://platform.acedata.cloud/documents/platform-service-detail?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=api_cost_preflight_readme_docs)
