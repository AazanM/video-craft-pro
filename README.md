# Video Craft Pro

Video Craft Pro connects Claude Code, Codex, or Cursor to the SaneDevs hosted library at `https://shop.sanedevs.com/mcp`. The plugin contains routing instructions only; all skills, styles, sounds, techniques, and direction references are fetched from the server for the active licence tier.

## Claude Code

In a Claude Code session, paste this one line:

```text
/plugin install video-craft-pro --marketplace AazanM/video-craft-pro
```

Claude Code adds the marketplace, installs the plugin, and asks for the required **Whop licence key**. Paste it once in the sensitive setup dialog; Claude Code stores it in its credential store. If it does not prompt during install, run `/plugin configure video-craft-pro@video-craft-pro`.

Check access any time with `/video-craft-pro:setup`. The setup command calls `account_status`. To change your key later, use `/plugin configure video-craft-pro@video-craft-pro` again.

## Codex

Set `VIDEO_CRAFT_KEY` in the environment used to launch Codex, then add this block to `~/.codex/config.toml`:

```toml
[mcp_servers.video_craft_pro]
url = "https://shop.sanedevs.com/mcp"
bearer_token_env_var = "VIDEO_CRAFT_KEY"
```

Codex reads the bearer token from that environment variable and sends it as the `Authorization` header.

## Cursor

Set `VIDEO_CRAFT_KEY` in the environment used to launch Cursor, then add this entry to `~/.cursor/mcp.json` (or your project's `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "video-craft-pro": {
      "url": "https://shop.sanedevs.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:VIDEO_CRAFT_KEY}"
      }
    }
  }
}
```

Restart the client after setting the environment variable and saving its config.

## If your subscription ends

The server checks your Whop membership whenever it serves the library. If the membership is no longer active, trialing, or completed, access stops and the server returns an authentication message with the setup page. Your client configuration remains installed; renew through Whop to restore access. The plugin does not bundle or retain the library content.
