---
name: video-craft-pro
description: Use when someone wants to make, plan, style or check a video with Video Craft Pro, get the full Video Craft plugin, browse its looks and references, or check their account.
---

# Video Craft Pro

Use the hosted library. Do not rely on old local copies or invent library content.

1. Call `account_status` first. If it reports a sign-in, subscription or access problem, explain it and ask the user to reconnect in app settings with Continue with Whop. Stop library work until that is fixed.
2. **Making a video on a computer with Claude Code or Codex:** if Video Craft is not installed, call `library_get` with id `video-craft-plugin`. It returns the full plugin and its install steps. Tell the user what it is and ask before downloading or installing it. Once installed, follow its guides. If it says locked, continue with the steps below.
3. **Choosing a style:** call `library_list` with kind `look`, show the preview links and let the user pick. `library_get` returns that look as editable source. Kinds `pack`, `style`, `technique` and `direction` hold the kit, tools, sounds and references.
4. **Planning:** call `plan_edit` with the planner id, total seconds, fps and ordered beats. Each beat has a short label and may include its spoken words or a word count. Use the rules, deliverables, timing and shots it returns. End frames are exclusive. Fix any beat that runs over before building.
5. Send no credentials, client data or private scripts. For private work use generic labels and word counts.
6. Show a still or short preview before the full render. Say which parts you could not render or check.
