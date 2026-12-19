# IP Knowledge Layer data-20261219-054019Z

Automated data release generated at `2026-12-19T05:40:19Z`.

GitHub Release: [data-20261219-054019Z](https://github.com/ipanalytics/IP-Knowledge-Layer/releases/tag/data-20261219-054019Z)

## Highlights

- 134,801 normalized knowledge records
- 134,801 prefix records
- 0 ASN signals
- 11 sources
- 2 collector errors

## Files To Pull

The same files are committed under `data/current` and attached to the GitHub Release for this run.

```bash
BASE="https://raw.githubusercontent.com/ipanalytics/IP-Knowledge-Layer/main/data/current"

curl -fsSLO "$BASE/summary.json"
curl -fsSLO "$BASE/source-index.json"
curl -fsSLO "$BASE/ip-knowledge.jsonl"
curl -fsSLO "$BASE/ip-knowledge.csv"
curl -fsSLO "$BASE/cloud-prefixes.csv"
curl -fsSLO "$BASE/asn-signals.csv"
curl -fsSLO "$BASE/cidr-tags.txt"
```

## Current Files

| File | Direct URL |
|---|---|
| `data/current/summary.json` | [`summary.json`](https://raw.githubusercontent.com/ipanalytics/IP-Knowledge-Layer/main/data/current/summary.json) |
| `data/current/source-index.json` | [`source-index.json`](https://raw.githubusercontent.com/ipanalytics/IP-Knowledge-Layer/main/data/current/source-index.json) |
| `data/current/ip-knowledge.jsonl` | [`ip-knowledge.jsonl`](https://raw.githubusercontent.com/ipanalytics/IP-Knowledge-Layer/main/data/current/ip-knowledge.jsonl) |
| `data/current/ip-knowledge.csv` | [`ip-knowledge.csv`](https://raw.githubusercontent.com/ipanalytics/IP-Knowledge-Layer/main/data/current/ip-knowledge.csv) |
| `data/current/cloud-prefixes.csv` | [`cloud-prefixes.csv`](https://raw.githubusercontent.com/ipanalytics/IP-Knowledge-Layer/main/data/current/cloud-prefixes.csv) |
| `data/current/asn-signals.csv` | [`asn-signals.csv`](https://raw.githubusercontent.com/ipanalytics/IP-Knowledge-Layer/main/data/current/asn-signals.csv) |
| `data/current/cidr-tags.txt` | [`cidr-tags.txt`](https://raw.githubusercontent.com/ipanalytics/IP-Knowledge-Layer/main/data/current/cidr-tags.txt) |

## Layers

| Layer | Records |
|---|---:|
| `hosting-cloud` | 89,061 |
| `satellite-internet` | 25,011 |
| `anonymity` | 11,979 |
| `crawler-bot` | 8,750 |

## Top Providers

| Provider | Records |
|---|---:|
| Azure | 68,590 |
| AWS | 17,987 |
| starlink | 16,231 |
| Tor | 11,979 |
| viasat | 5,050 |
| Amazon | 3,131 |
| The Trade Desk | 2,615 |
| Google Cloud | 1,169 |
| Oracle Cloud | 1,121 |
| turksat | 979 |

## Sources

| Source | Records |
|---|---:|
| `azure` | 68,590 |
| `sat-geoip` | 25,011 |
| `aws` | 17,987 |
| `tor-radar` | 11,979 |
| `crawler-scope` | 8,750 |
| `gcp-cloud` | 1,169 |
| `oracle-cloud` | 1,121 |
| `gcp-goog` | 148 |
| `fastly` | 24 |
| `cloudflare-v4` | 15 |
| `cloudflare-v6` | 7 |

## Collector Errors

| Collector | Error |
|---|---|
| `collect_github` | `HTTP Error 403: rate limit exceeded` |
| `collect_vpn_asn` | `local VPN ASN summary not found; skipped in standalone runs` |

## Notes

- ASN signals are aggregate provider-to-ASN evidence, not raw VPN IP publication.
- Snapshot retention keeps compact summary snapshots only; full current data is in `data/current` and release assets.
