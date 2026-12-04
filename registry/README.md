# BrowserPair MCP Registry metadata

This repository includes the public metadata for BrowserPair's official remote MCP server.

- Server: `com.browserpair/browserpair`
- Version: `1.1.0`
- Endpoint: `https://mcp.browserpair.com`
- Integration packages: [BrowserPair/browserpair-integrations](https://github.com/BrowserPair/browserpair-integrations)
- [Current listing in the official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.browserpair%2Fbrowserpair/versions/latest)

The registry entry describes how clients connect to the hosted service. It does not publish BrowserPair's application or extension source code.

Registry versions are independent of BrowserPair extension versions. Registry version 1.1.0 and the Chrome Web Store release 0.5.7 were verified on 4 December 2026. Consult each listing for later releases.

[Remote MCP documentation](https://docs.browserpair.com/remote-mcp) · [MCP Registry](https://registry.modelcontextprotocol.io/)

## Product permissions

Neither mode imposes a BrowserPair website allowlist or a mode-specific capability list. Actual MCP tools depend on the connection; Chrome protected pages, host permissions, managed policy, browser scope and task intent still apply. Standard asks only before payments and purchases, sign-in, account or security changes, deleting, sending or publishing, and passwords or secrets. File uploads and downloads are enabled by default in both modes and can be disabled separately in account Permissions. Developer has no mode confirmations. Task-requested confirmations and Chrome site permissions still apply; Chrome may ask you to grant site access.

External MCP and REST observation APIs do not disclose protected categories, even in Developer mode. Complete required sensitive user steps in Chrome. See [Sensitive access](https://docs.browserpair.com/sensitive-access).
