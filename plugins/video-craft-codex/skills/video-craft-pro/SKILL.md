---
name: video-craft-pro
description: Use when someone requests a Video Craft Pro edit plan, timing cues, account check or video reference search.
---

# Video Craft Pro library router

For Video Craft Pro requests, use the hosted library. Do not rely on local copies or invent library content.

1. Call `account_status` first. If it reports an authentication, subscription, or access problem, explain the message and ask the user to reconnect in app settings with Continue with Whop. Do not continue with library work until access is fixed.
2. Call `library_list` to see the available library. If a kind filter helps, request the relevant `skill`, `style`, `sound`, `technique`, or `direction` kind.
3. For an unlocked skill, call plan_edit with its id, total seconds, fps and an ordered beats array. Each beat has a short label and an optional spoken word count. Use generic labels for private material. Send no credentials, media, private scripts or client data.
4. Use the returned frame ranges and cues to build the edit with the user's tools. End frames are exclusive. Resolve reading time and speech overruns before rendering. Use library_get for relevant unlocked style, technique and direction references only.
5. Show the user a preview and flag any parts you could not render. Never request source files or install local skills from Pro.
