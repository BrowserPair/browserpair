# BrowserPair MCP Registry metadata

This repository includes the public metadata for BrowserPair's official remote MCP server.

- Server: `com.browserpair/browserpair`
- Version: `1.1.0`
- Endpoint: `https://mcp.browserpair.com`
- Integration packages: [BrowserPair/browserpair-integrations](https://github.com/BrowserPair/browserpair-integrations)
- [Current listing in the official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.browserpair%2Fbrowserpair/versions/latest)

The registry entry describes how clients connect to the hosted service. It does not publish BrowserPair's application or extension source code.

Registry metadata versions are independent of the extension and ChatGPT plugin versions. The descriptor in this directory matches the active registry version 1.1.0, checked on 26 December 2026; consult the [official registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.browserpair%2Fbrowserpair/versions/latest) and the [Chrome Web Store listing](https://chromewebstore.google.com/detail/agdomhjeahcbelohnmjmbldeldclnoof) for their current versions.

[Remote MCP documentation](https://docs.browserpair.com/remote-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/)

## Product permissions

Neither mode imposes a BrowserPair website allowlist or a mode-specific capability list. Actual MCP tools depend on the connection; Chrome protected pages, host permissions, managed policy, browser scope and task intent still apply. Standard asks only before payments and purchases, sign-in, account or security changes, deleting, sending or publishing, and passwords or secrets. File uploads and downloads are enabled by default in both modes and can be disabled separately in account Permissions. Developer requires an explicit acknowledgement and adds no mode confirmations. Task-requested confirmations and Chrome site permissions still apply; Chrome may ask you to grant site access.

The remote endpoint also supports `https://mcp.browserpair.com/mcp`. OAuth-capable AI apps sign in and select a browser; agent-key integrations use a scoped Bearer credential. The registry descriptor is not a substitute for authorization or the actual advertised tools. See [Remote MCP](https://docs.browserpair.com/remote-mcp).

External MCP and REST observation APIs do not disclose protected categories, even in Developer mode. Complete required sensitive user steps in Chrome. See [Sensitive access](https://docs.browserpair.com/sensitive-access).
