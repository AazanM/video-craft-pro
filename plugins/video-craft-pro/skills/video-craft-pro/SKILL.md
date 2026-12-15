---
name: video-craft-pro
description: Use before any video work, including planning, writing, directing, generating, editing, or checking a video. Connects to the licensed Video Craft Pro library and installs the relevant hosted skills when needed.
---

# Video Craft Pro library router

Before doing any video work, use the hosted library. Do not rely on local copies or invent library content.

1. Call `account_status` first. If it reports an authentication, subscription, or access problem, explain the message and direct the user to their Whop orders and `https://shop.sanedevs.com/pro`. Do not continue with library work until access is fixed.
2. Call `library_list` to see the available library. If a kind filter helps, request the relevant `skill`, `style`, `sound`, `technique`, or `direction` kind.
3. Choose items that fit the user's video task. Check the item's tier and `locked` status. Call `library_get` for the relevant items to read their manifests and content. A locked response names the plan needed; explain that clearly and continue only with items the user's plan unlocks.
4. For each relevant skill, call `skill_install` and install every returned file under `.claude/skills/<id>/`, creating parent directories as needed. Write text files as provided and download file URLs to their returned paths. Do not overwrite a user's existing skill without checking first.
5. Use the installed skills and hosted references to guide the work. Fetch more library items with `library_get` when the task needs them; do not assume the starter tier includes full-tier material.

The hosted server is the source of truth. This plugin contains routing instructions only, never library content.
