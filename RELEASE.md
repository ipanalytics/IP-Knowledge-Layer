# IP Knowledge Layer data-20261226-063249Z

Automated data release generated at `2026-12-26T06:32:49Z`.

GitHub Release: [data-20261226-063249Z](https://github.com/ipanalytics/IP-Knowledge-Layer/releases/tag/data-20261226-063249Z)

## Highlights

- 108,530 normalized knowledge records
- 108,530 prefix records
- 0 ASN signals
- 10 sources
- 3 collector errors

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
| `hosting-cloud` | 97,019 |
| `anonymity` | 11,511 |

## Top Providers

| Provider | Records |
|---|---:|
| Azure | 68,668 |
| AWS | 17,997 |
| Tor | 11,511 |
| GitHub | 7,811 |
| Oracle Cloud | 1,180 |
| Google Cloud | 1,169 |
| Google | 148 |
| Fastly | 24 |
| Cloudflare | 22 |

## Sources

| Source | Records |
|---|---:|
| `azure` | 68,668 |
| `aws` | 17,997 |
| `tor-radar` | 11,511 |
| `github-meta` | 7,811 |
| `oracle-cloud` | 1,180 |
| `gcp-cloud` | 1,169 |
| `gcp-goog` | 148 |
| `fastly` | 24 |
| `cloudflare-v4` | 15 |
| `cloudflare-v6` | 7 |

## Collector Errors

| Collector | Error |
|---|---|
| `collect_crawler_scope` | `HTTP Error 503: Backend.max_conn reached` |
| `collect_sat_geoip` | `HTTP Error 503: Backend.max_conn reached` |
| `collect_vpn_asn` | `local VPN ASN summary not found; skipped in standalone runs` |

## Notes

- ASN signals are aggregate provider-to-ASN evidence, not raw VPN IP publication.
- Snapshot retention keeps compact summary snapshots only; full current data is in `data/current` and release assets.
