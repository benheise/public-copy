# iptoasn.com database

A copy of the IP-to-ASN and IP-to-country database published at [iptoasn.com](https://iptoasn.com/), maintained by
Frank Denis.

- **Licence:** public domain, under the [Open Data Commons Public Domain Dedication and License (PDDL) v1.0](https://opendatacommons.org/licenses/pddl/1-0/), as iptoasn.com states.
- **Retrieved:** 2026-12-14 02:52 UTC from `https://iptoasn.com/data/`.
- **Data date:** every file's `Last-Modified` is 2026-11-01 (09:38:42 to 09:38:50 UTC). The site says the data is
  updated hourly, but the published files had not changed since then.

| File | Contents | Columns | Rows |
|---|---|---|---|
| `ip2asn-v4.tsv.gz` | IPv4 to ASN | `range_start range_end AS_number country_code AS_description` | 540,291 |
| `ip2asn-v4-u32.tsv.gz` | IPv4 to ASN, addresses as 32-bit unsigned integers | as above | 540,291 |
| `ip2asn-v6.tsv.gz` | IPv6 to ASN | as above | 178,858 |
| `ip2asn-combined.tsv.gz` | IPv4 and IPv6 to ASN | as above | 719,149 |
| `ip2country-v4.tsv.gz` | IPv4 to country | `range_start range_end country_code` | 540,291 |
| `ip2country-v4-u32.tsv.gz` | IPv4 to country, addresses as 32-bit unsigned integers | as above | 540,291 |
| `ip2country-v6.tsv.gz` | IPv6 to country | as above | 178,858 |

Files are tab-separated and gzip-compressed, exactly as downloaded. Unrouted ranges have AS number `0`, country
`None` and description `Not routed`.

Check the files:

```sh
sha256sum -c SHA256SUMS
```

| File | ETag |
|---|---|
| `ip2asn-combined.tsv.gz` | `"6ae708aa-a72abe"` |
| `ip2asn-v4.tsv.gz` | `"6ae708a2-84b4c7"` |
| `ip2asn-v4-u32.tsv.gz` | `"6ae708a3-9008a8"` |
| `ip2asn-v6.tsv.gz` | `"6ae708a3-2276e5"` |
| `ip2country-v4.tsv.gz` | `"6ae708a4-308cf1"` |
| `ip2country-v4-u32.tsv.gz` | `"6ae708a4-398590"` |
| `ip2country-v6.tsv.gz` | `"6ae708a5-111cb5"` |
