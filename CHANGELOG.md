# Changelog

All notable changes to this project are documented in this file. Earlier releases: the git history.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.0] - 2026-11-26

### Added

- MCP 2026-07-28 on both transports, beside the handshake revisions. A 2026-07-28 client sends no `initialize`: it asks `server/discover` and puts its protocol version and capabilities in every request. The stdio server answers it through the 2.x Python SDK; the HTTP transport validates the request headers against the body as the revision requires (`-32020` on a mismatch, `-32022` with the supported list on an unknown version, HTTP 404 for methods the revision dropped) and answers with a plain JSON body, `resultType`, and `ttlMs`/`cacheScope` on the tool list. Clients that open with `initialize` are answered exactly as before.
- `/health` lists every protocol revision the HTTP transport answers in `protocols`.

### Changed

- The stdio server is built on `MCPServer` from the 2.x `mcp` SDK instead of `FastMCP`; the dependency is now `mcp>=2.3.0,<3`. The tool list a client receives is byte-identical to 0.6.4 (compared over stdio against the 1.30 SDK).

## [0.6.4] - 2026-10-28

### Security

- Keyless HTTP is now refused by default even for loopback sockets owned by the server's user: arbitrary same-user proxies and tunnels are indistinguishable from direct clients. Set a bearer key for normal HTTP use. `AIMARKET_MCP_LOCAL_RELAY=1` explicitly trusts local TCP callers, including such relays; the caller must still pass loopback Host/peer, Origin, forwarding-header and socket-owner checks. Where Linux socket tables are absent, `AIMARKET_MCP_LOCAL_UNVERIFIED=1` is additionally required. Removed process-name/listener heuristics that missed multiprocess proxies. Closes Vulnetix GCVE-110-VULN-PYPI-2026-000640.
