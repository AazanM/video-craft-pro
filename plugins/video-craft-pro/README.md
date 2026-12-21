# Video Craft Pro

Use the hosted Video Craft Pro library to plan edits and look up references with an existing Whop membership.

In Claude Code, enter `/plugin install video-craft-pro --marketplace AazanM/video-craft-pro`. Open `/mcp` and choose the plugin to authenticate. In Codex or Cursor, follow the [app setup guide](https://shop.sanedevs.com/pro#connect-agent) or add `https://shop.sanedevs.com/mcp` as a remote HTTP MCP server with OAuth.

Choose **Continue with Whop** and sign in with the account you used for Video Craft Pro. If you previously configured a static authorization header, remove it before connecting.

Try “Use Video Craft Pro to plan a 10-second reel at 30 fps with a question, demo and reveal.”

Use generic beat labels. The server receives timing information and checks membership on each request. Keep private scripts, credentials and client data out of tool inputs. [Terms and privacy](https://shop.sanedevs.com/terms)

## Data and support

The skill calls only the Video Craft Pro server. Whop handles sign-in and membership checks. The server stores account and membership identifiers for authorization. It processes beat labels, timing and word counts to generate the edit plan without saving those inputs as a project. Reference usage records can persist beyond 30 days and include a copy identifier, usage count, last item and timestamp.

For help connecting, see the [setup guide](https://shop.sanedevs.com/pro#connect-agent) or contact [SaneDevs support](mailto:aazanm@sanedevs.com).
