# Resto Mojo

Find restaurants, check calendars and manage reservations from an assistant using [Resto Mojo](https://restomojo.com/connect). This repository contains the installation files for our hosted Model Context Protocol (MCP) server.

**Server URL** `https://mcp.restomojo.com/mcp`

**Transport** Streamable HTTP

**Sign-in** OAuth with dynamic client registration and PKCE

## Connect

1. In a compatible assistant, add a custom remote MCP server called **Resto Mojo**. Use the server URL above. In Claude, use **Settings → Connectors → Add custom connector**.
2. Sign in on Resto Mojo. Check the requesting client, the return address and the listed permissions before you approve.
3. Ask “Which restaurants near me can I watch?” or “Show my upcoming reservations.” Availability depends on the market, linked reservation platform and account.

With Gemini CLI, install the extension from this repository.

```sh
gemini extensions install https://github.com/Resto-Mojo/resto-mojo-mcp
```

Restart Gemini CLI and run `/mcp auth resto-mojo` if prompted. With Claude Code, use the following command, then run `/mcp` and choose **Authenticate**.

```sh
claude mcp add --transport http resto-mojo https://mcp.restomojo.com/mcp
```

For other clients, see the [setup guide and command reference](https://restomojo.com/connect). The remote server requires no local process or API key. A client may request a subset of permissions. If a permission is missing, review the requested access when you reconnect.

## What you can do

- Find restaurants by name or market, get suggestions and inspect calendar dates.
- Preview a watch, edit an existing window, change priorities or leave selected queues.
- Review upcoming and past reservations, see booking statistics and preview a cancellation.
- View account status and reservation fees, manage a profile, check referrals and access plan options. Complete sensitive account changes and checkout in a browser.

**A watch can book automatically and fees may apply.** Times use the restaurant’s local clock. A watch from 7 to 7:30 pm includes 7:00, 7:15 and 7:30. Review the dates, party size, time window, automatic booking details and maximum charge before approving a specific preview. A preview alone leaves your bookings unchanged.

Keep passwords, verification codes and payment details out of chat. Use Resto Mojo settings to manage linked accounts or revoke access. Use the [privacy policy](https://restomojo.com/privacy) to review how we handle your information.

## Support and terms

Email [support@restomojo.com](mailto:support@restomojo.com) for help. Omit credentials, tokens and reservation details from public issues.

Published by Mazzanfar Labs LLC, doing business as Resto Mojo. The connector is [proprietary](LICENSE) and subject to the [Resto Mojo terms](https://restomojo.com/terms).
