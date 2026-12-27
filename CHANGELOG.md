# Changelog

All notable changes to this project are documented in this file. Earlier releases: the git history.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.2] - 2026-12-25

### Security

- Fetched or returned text can no longer close the `<untrusted>` wrapper. The tool descriptions tell the model that what sits inside `<untrusted>…</untrusted>` is data, and only `[system]`-style markers were removed from it: a page, a search snippet, a capability name or a seller's result holding a literal `</untrusted>` (also in its entity-escaped form, which survives tag stripping) ended the wrapper itself and put its next sentence after it. Such tags are now removed from the content before it is wrapped.
- `web_fetch` refuses every address that is not a global one. Python does not count the shared address space 100.64.0.0/10 as private, so the guard let through carrier-grade NAT, the addresses of an overlay network the server is on, and 100.100.100.200 (a cloud metadata address).

### Fixed

- `market_invoke` and `market_status` state the order of payment as it is. They said the free trial is spent first and the prepaid balance after it; with `AIMARKET_API_KEY` set the balance pays from the first call and the trial covers only a call the balance cannot. The description of `market_invoke` changed for this, so its tool definition differs from 0.7.1.
- A paid `market_invoke` that got no answer is not bought twice on the retry. With `AIMARKET_API_KEY` set, the call went to the hub with a 30-second deadline and no `Idempotency-Key`: after a timeout it was not known whether it had run and been charged, and calling again was a second purchase. Every paid call now carries a key; after a timeout the same arguments go out under the same key, the hub answers with the first result, and the tool says that the retry is safe. Two calls with the same arguments that both got an answer are still two purchases.

## [0.7.1] - 2026-12-18

### Security

- Floors for the dependencies whose lowest allowed versions had published advisories. With the ranges of 0.7.0 alone, the lowest installation a resolver could pick held 83 known advisories in seven packages (anyio, cryptography, httpx2, opentelemetry-api, pyjwt, python-multipart, zipp), and package scanners rate the declared range rather than what an install happens to get: one listed GHSA-6q48-6c7w-9gw2 (certifi with the emSign roots) against 0.7.0. New minimums, each the first release with no advisory in OSV on 2026-12-18: certifi 2026.10.18, anyio 4.14.2, cryptography 50.0.0, httpx2 2.12.0, opentelemetry-api 1.45.2, pyjwt 2.15.0, python-multipart 0.0.31. A fresh install already resolved to newer versions, so it does not change.
- `httpx>=0.28.0` (was 0.27.1): 0.27.1 pulls `sniffio` 0.0.0, which has no project file and cannot be built, so the lowest declared installation could not be made at all.

No code or tool definition changed.

## [0.7.0] - 2026-11-26

### Added

- MCP 2026-07-28 on both transports, beside the handshake revisions. A 2026-07-28 client sends no `initialize`: it asks `server/discover` and puts its protocol version and capabilities in every request. The stdio server answers it through the 2.x Python SDK; the HTTP transport validates the request headers against the body as the revision requires (`-32020` on a mismatch, `-32022` with the supported list on an unknown version, HTTP 404 for methods the revision dropped) and answers with a plain JSON body, `resultType`, and `ttlMs`/`cacheScope` on the tool list. Clients that open with `initialize` are answered exactly as before.
- `/health` lists every protocol revision the HTTP transport answers in `protocols`.

### Changed

- The stdio server is built on `MCPServer` from the 2.x `mcp` SDK instead of `FastMCP`; the dependency is now `mcp>=2.3.0,<3`. The tool list a client receives is byte-identical to 0.6.4 (compared over stdio against the 1.30 SDK).

## [0.6.4] - 2026-10-28

### Security

- Keyless HTTP is now refused by default even for loopback sockets owned by the server's user: arbitrary same-user proxies and tunnels are indistinguishable from direct clients. Set a bearer key for normal HTTP use. `AIMARKET_MCP_LOCAL_RELAY=1` explicitly trusts local TCP callers, including such relays; the caller must still pass loopback Host/peer, Origin, forwarding-header and socket-owner checks. Where Linux socket tables are absent, `AIMARKET_MCP_LOCAL_UNVERIFIED=1` is additionally required. Removed process-name/listener heuristics that missed multiprocess proxies. Closes Vulnetix GCVE-110-VULN-PYPI-2026-000640.
