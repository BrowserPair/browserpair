<p align="center"><img src="https://browserpair.com/mark.svg" width="72" alt="BrowserPair logo"></p>

# BrowserPair — AI agents in your signed-in Chrome

BrowserPair connects ChatGPT, Claude and custom AI agents to the Chrome profile you already use. Choose Standard or Developer mode, review required confirmations, and verify the outcome.

**This is the official product and community hub. The application source is private and maintained separately.**

[ChatGPT plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac5859a310c8191b959b4cfd69b2668) · [Start free](https://app.browserpair.com/) · [Website](https://browserpair.com/) · [Documentation](https://docs.browserpair.com/) · [Chrome extension](https://chromewebstore.google.com/detail/agdomhjeahcbelohnmjmbldeldclnoof) · [Changelog](https://browserpair.com/changelog/)

For the currently published extension version, see the [Chrome Web Store listing](https://chromewebstore.google.com/detail/agdomhjeahcbelohnmjmbldeldclnoof).

## Get started

1. On a computer with Chrome, install the [Chrome extension](https://chromewebstore.google.com/detail/agdomhjeahcbelohnmjmbldeldclnoof) and pair your browser in the [BrowserPair app](https://app.browserpair.com/). Confirm that the intended profile is online.
2. For ChatGPT, open the [published BrowserPair plugin](https://chatgpt.com/plugins/plugin_asdk_app_6ac5859a310c8191b959b4cfd69b2668) and choose **Connect** ([setup guide](https://docs.browserpair.com/chatgpt)). For Claude, [another AI app](https://docs.browserpair.com/connect-ai-app), [Remote MCP](https://docs.browserpair.com/remote-mcp), or [REST](https://docs.browserpair.com/rest-api), follow the corresponding integration guide.
3. Confirm the chosen browser and task intent. Review the account-wide Standard or Developer mode; Developer requires explicit acknowledgement.
4. Start with a read-only task, for example “Open example.com and tell me the page heading.” Review approvals when requested and inspect the result.

The published ChatGPT plugin connects through OAuth without manual MCP server setup. For tasks started inside BrowserPair, configure your own Agent Model. An external MCP agent remains the Agent Model and does not require that managed-model setup; an OAuth connection does not require a separate agent key. Read the [quickstart](https://docs.browserpair.com/quickstart) for the current UI.

## What can I use it for?

| Task | Useful result | Boundary |
| --- | --- | --- |
| Research and product comparisons | Source-linked comparison with prices, dates and uncertainties | No purchase implied |
| Work in an authenticated dashboard | Read visible statuses and summarize findings | Only authorized websites and data |
| Prepare a form | Fill a user-provided draft and surface validation errors | Review before submission |
| Repeat a documented workflow | Follow a reusable Skill with evidence at each important step | A Skill never adds authority |

Capabilities depend on the website, the agent and your granted permissions. These are workflow examples, not guarantees for every site.

## How BrowserPair works

- **Your Chrome:** signed-in sessions remain in your browser profile; the extension observes pages and performs browser actions, normally in background task tabs.
- **Scoped access:** keys select browsers and tasks record the requested work.
- **Human approval:** Standard pauses for sensitive operations; immutable task confirmations apply in both modes.
- **Durable tasks:** task identity and state survive normal reconnects.
- **Outcome verification:** outcomes are checked on the page. Uncertain steps are never repeated automatically.

Task observations may be processed by the connected AI provider. Existing browser sessions staying on-device does not mean every piece of task data stays local. See [Security](https://browserpair.com/security), [Privacy](https://browserpair.com/privacy) and [Sensitive access](https://docs.browserpair.com/sensitive-access).

Agents can inspect bounded full-document observations, including offscreen interactive references, and search captured page text. Unloaded or virtualized content may require scrolling or another observation. Only evidence actually captured can support a verified result.

An MCP client should call `tools/list` and use its advertised tool surface, current task state, and observation references. OAuth clients receive named actions; agent-key MCP clients use `task_respond`. The published ChatGPT plugin exposes a narrower surface than some other connections. See [Remote MCP](https://docs.browserpair.com/remote-mcp) for the current contract.

## BrowserPair or Playwright?

Use BrowserPair when your own signed-in profile and user-controlled agent authority are central to the workflow. Use Playwright when you need programmable tests, isolated browser contexts or deterministic CI automation. They serve different needs; choose by the session and verification requirements.

Read the [BrowserPair, Playwright, and Browser Use comparison](https://docs.browserpair.com/compare-browser-automation) for existing-session support and integration choices.

## Plans and usage

Free starts with 50 monthly task credits, one connected browser and two active agent keys. Accounts originally entitled to 100 Free credits keep that allowance, including when returning from Pro. Pro costs €5/month and includes 2,000 credits per billing period, up to five browsers, ten active agent keys and in-app live support. Active Pro accounts can buy 1,000 additional credits for €3; purchased credits never expire and remain attached to the account after cancellation. Free resets at 00:00 UTC on the first of each month; Pro resets each billing period. Unused monthly credits do not carry over.

A browser-accepted task normally uses one credit; individual clicks, browser time and screenshots are not separately billed by BrowserPair. A request your browser never accepts costs nothing. The [changelog](https://browserpair.com/changelog/) also documents that tasks cancelled or blocked before any page action occurs do not consume a monthly credit. Reconnection or an identical idempotent creation retry does not charge a second task. A separate AI provider may charge for its services. Refer to [current pricing](https://browserpair.com/pricing/) and your account's usage for the applicable allowance and reset time.

If a task cannot safely continue, stop it rather than replaying an uncertain action. Cancellation does not undo website changes or prove whether an uncertain action executed. Task-created tabs stay open by default; keeping tabs is useful for manual review. A user-owned tab is never closed by task cleanup.

## Public resources

- [Documentation](https://docs.browserpair.com/): setup, permissions, task semantics and API reference.
- [Examples](https://github.com/BrowserPair/examples): minimal integration code and connection recipes.
- [Integrations](https://github.com/BrowserPair/browserpair-integrations): official client and editor integration resources.
- [Skills](https://github.com/BrowserPair/skills): reusable task knowledge and verification checklists.
- [Awesome browser agents](https://github.com/BrowserPair/awesome-browser-agents): tools, frameworks and evaluation resources across the ecosystem.

## Guides and integration metadata

- [Browser sessions and data flow](https://docs.browserpair.com/browser-session-data-flow): what stays in Chrome and what observations can reach an AI provider.
- [Read an authenticated dashboard](https://docs.browserpair.com/read-authenticated-dashboard): a bounded workflow for ChatGPT or Claude.
- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers/com.browserpair%2Fbrowserpair/versions/latest): `com.browserpair/browserpair`, remote Streamable HTTP.
- [Product facts](./product.json) and [registry metadata](./registry/): maintained public integration references.

## Frequently asked questions

**Does BrowserPair include an AI subscription?**

Your AI app or configured model provider supplies the model. Check [pricing](https://browserpair.com/pricing) for current BrowserPair limits and billing.

**Can a web page or Skill grant more permissions?**

No. Page content, screenshots, model output and Skills cannot expand the user's authority.

**What happens after a disconnect or an uncertain click?**

Read the current task state and obtain fresh evidence. Do not blindly repeat a potentially completed action. See [task semantics](https://docs.browserpair.com/task-semantics).

**Is BrowserPair open source?**

The public resources in this organization are available under their own licenses. The hosted product and extension source are maintained privately.

## Help and feedback

Use this repository's Issues for reproducible public product reports and feature requests. Include the expected behavior, actual behavior, browser/extension version and redacted reproduction steps. Do not post agent keys, cookies, account identifiers, private page content or unredacted logs.

Use [Support](https://browserpair.com/support/) for account-specific questions, [Security](https://browserpair.com/security/) for responsible disclosure, and the [feedback portal](https://feedback.browserpair.com/) for product suggestions. Check [service status](https://status.browserpair.com/) before reporting an outage.

Contributions to docs, examples and Skills belong in their respective repositories.

## Permission modes

Neither mode imposes a BrowserPair website allowlist or a mode-specific capability list. Actual MCP tools depend on the connection; Chrome protected pages, host permissions, managed policy, browser scope and task intent still apply. Standard asks only before payments and purchases, sign-in, account or security changes, deleting, sending or publishing, and passwords or secrets. File uploads and downloads are enabled by default in both modes and can be disabled separately in account Permissions. Developer requires an explicit acknowledgement and adds no mode confirmations. Task-requested confirmations and Chrome site permissions still apply; Chrome may ask you to grant site access.

Sign in with Google, GitHub or email/password. Remote MCP: `https://mcp.browserpair.com` (`/mcp` is also supported); REST: `https://api.browserpair.com`.

External MCP and REST observation APIs do not disclose protected categories, even in Developer mode. Complete required sensitive user steps in Chrome. See [Sensitive access](https://docs.browserpair.com/sensitive-access).
