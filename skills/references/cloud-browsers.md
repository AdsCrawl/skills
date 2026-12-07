# Saved Cloud Browser lifecycle helper

This reference accompanies `scripts/cloud_browser.py`. The helper creates, lists, queries, starts and stops saved profiles; it does not print cookies, proxy credentials or signed connection URLs. It is not a temporary `/cdp/sessions` client.

## Current API contract

- Profile CRUD/start/stop use account `x-api-key` authentication. CDP/file endpoints also accept documented session authentication; Live requires the owner to sign in.
- Create saves `browserSettings`. Choose a managed `countryCode` or custom `proxy`; neither means `GLOBAL`. Custom proxy credentials belong in separate username/password fields.
- Start sends `{}` and reuses saved settings. `includeCdp` defaults to true; optional false omits CDP issuance. Start-body proxy/cookie fields do not override saved settings. Update the profile before changing them.
- Start returns running status and attempts to return `runtime.cdpBaseUrl`, alongside the owner-authenticated `runtime.connectUrl`. A null CDP URL with `cdpErrorCode` can still mean a running browser. Fetch `/cloud-browsers/{id}/sessions/{sessionId}/cdp-endpoint` without restarting.
- Profile IDs persist; session IDs change each run. Detail returns the profile directly, not wrapped in data.
- Billing runs from readiness until stop and resource release, at 20 credits per started minute. Running capacity includes starting/running/stopping, and is freed only once stopped. Closing Live or CDP is not stop.
- PATCH `browserSettings` replaces all saved settings except omitted cookies are retained; `cookies: []` clears them on next start. The removed `/cloud-browsers/launch` returns 410.

## CLI configuration

Python 3.9+ and the standard library are sufficient. Set `ADSCRAWL_API_KEY` through your secret mechanism. `ADSCRAWL_BASE_URL` defaults to `https://api.adscrawl.net`; alternate origins require HTTPS, except loopback test servers.

At **create**, `--country US` saves managed routing. If no country or proxy environment is supplied, create saves `GLOBAL`. To save a custom proxy at create, set `ADSCRAWL_PROXY_SERVER`, and either both `ADSCRAWL_PROXY_USERNAME` / `ADSCRAWL_PROXY_PASSWORD` or neither. Proxy settings and `--country` conflict. This helper accepts HTTP, HTTPS and SOCKS5 proxy URLs with an explicit port; use the API directly for other supported settings.

At **start**, the helper ignores proxy environment variables and starts the saved profile. Use `--without-cdp` only if no external CDP URL is needed. `--request-timeout` defaults to 200 seconds, accommodating browser startup; a timeout still requires a status check before another start.

The helper outputs safe ID/status/quota fields only. Use the documented API in your application to retrieve and privately pass the CDP and Live URLs. The helper does not implement arbitrary settings updates or file transfer.

```bash
# Requires ADSCRAWL_API_KEY and Python 3.9+. Run from the skill directory.
set -euo pipefail
ADSCRAWL_BROWSER_ID=$(python3 scripts/cloud_browser.py create --country US \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])')
cleanup() {
  python3 scripts/cloud_browser.py stop "$ADSCRAWL_BROWSER_ID" || {
    echo 'Cleanup is unconfirmed; query this profile and retry stop.' >&2
    return 1
  }
}
trap cleanup EXIT
python3 scripts/cloud_browser.py start "$ADSCRAWL_BROWSER_ID"
python3 scripts/cloud_browser.py get "$ADSCRAWL_BROWSER_ID"
# Run authorized browser work here, using private CDP / Live URLs.
python3 scripts/cloud_browser.py stop "$ADSCRAWL_BROWSER_ID"
trap - EXIT
```

Stop has no request body. A 200 stopped response confirms shutdown; 202 means another stop is in progress. Poll detail with `--poll-attempts` (default 30) and `--poll-interval` (default 2 seconds). A limit/error exits nonzero and reports unconfirmed cleanup. If stop returns `409 CDP_SESSION_STARTING`, query until startup resolves and retry stop on the same profile.

## Errors

- 400: correct saved settings, malformed proxy or country/proxy conflict; do not add a top-level proxy to start.
- 401/403/404: check key, ownership and profile ID.
- 402: check the credit balance, requiredCredits and account entitlements before retrying.
- 409: inspect existing runtime, saved-profile limit or running capacity; a stopping runtime still counts.
- 502/503/504 or transport failure: preserve uncertainty and query profile state. Do not hot-loop starts or switch to an unintended direct route.

## Agent handoff and files

Connect a CDP-capable Agent to `runtime.cdpBaseUrl`; open Live to supervise it. Pause automation for human login/verification. After the owner finishes in Live, have the Agent read the current page before resuming. Signed CDP URLs grant session control; human input in Live is not security isolation from that Agent.

File transfer requires a lease obtained on the WebSocket that uses the files. Keep it open. See the current [CDP file guide](https://docs.adscrawl.net/guides/cloud-browser-cdp-files) for upload/download paths, limits and cleanup. Up to four CDP connections share a session.

## Validation and release

Run `python3 -m unittest discover -s tests -v` from the repository root. The tests use a local mock server and fake credentials; they do not verify live startup, proxy egress, billing or production quota enforcement. Repository changes do not automatically update installed skills or marketplace packages.

References: [create](https://docs.adscrawl.net/api-reference/cloud-browsers-create), [start](https://docs.adscrawl.net/api-reference/cloud-browsers-start), [CDP](https://docs.adscrawl.net/api-reference/cloud-browsers-cdp-endpoint), [stop](https://docs.adscrawl.net/api-reference/cloud-browsers-stop).
