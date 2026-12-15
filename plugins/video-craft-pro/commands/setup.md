---
description: Set or check your Video Craft Pro licence
---

# Video Craft Pro setup

Your licence key is saved as a sensitive value in Claude Code's credential store. To add it or replace it, run `/plugin configure video-craft-pro@video-craft-pro` and paste the key from your Whop orders into the **Whop licence key** field. Keep the key private.

After saving it, check the connection now by calling the `account_status` MCP tool. Report the tier and unlocked item count if it works. If it fails, show the server's message and point the user to their Whop orders and `https://shop.sanedevs.com/pro`.

If the plugin was just configured and the tool is not connected yet, ask the user to run `/reload-plugins`, then run `/video-craft-pro:setup` again.
