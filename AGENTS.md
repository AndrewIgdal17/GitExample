# GitExample

## Cursor Cloud specific instructions

### What this is
A single-file Python 3 CLI (`PV_watts_OG_v0.py`) that estimates a solar PV array's
annual energy output by calling the NREL PVWatts v6 API.

Usage:

```
python3 PV_watts_OG_v0.py <lat> <lon> <system_capacity_kW>
# e.g. python3 PV_watts_OG_v0.py 39.74 -104.99 4
```

The only third-party dependency is `requests` (already present in the base image
and reinstalled by the update script). No secret is needed: the NREL API key is
hardcoded in the script.

### Lint / build / run
- Lint/compile check: `python3 -m py_compile PV_watts_OG_v0.py`
- Run: the `python3 PV_watts_OG_v0.py ...` command above.

### Non-obvious caveats
- The host `developer.nrel.gov` currently has **no public DNS records** (verified
  via Google and Cloudflare DoH — they return NOERROR with only the `gov` SOA).
  Environment egress is unrestricted (github, pypi, api.data.gov, google all
  reach), so this is an upstream/API-host issue, not an egress block. Live runs
  therefore fail with `NameResolutionError` / `requests.exceptions.ConnectionError`.
- The script has no handling for DNS/connection errors — it only checks the HTTP
  status code — so an unreachable host produces a traceback rather than the
  friendly "location without data" message.
- To exercise the parsing/formatting logic without the live API, mock the HTTP
  boundary: patch `requests.get` (status check) and `urllib.request.urlopen`
  (the JSON body), then run the script (e.g. via `runpy.run_path`). It reads only
  `station_info.state` and `outputs.ac_annual` from the PVWatts v6 response.
