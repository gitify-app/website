---
title: "How do I edit Gitify settings and filters in a file?"
category: "Using Gitify"
order: 8
---

In Gitify 8.4 or later, go to **Settings → Configuration file**. Choose **Open file** to edit `config.json` or **Show in folder** to find it on disk.

For example, to turn off sticky repository headers, set `"stickyRepositoryHeaders": false` inside the existing `settings` object. Keep your other settings and filters. Remove a key to restore its default.

Gitify watches the file and applies saved changes. If an edit is invalid, Gitify keeps the last working settings and pauses writes until you fix the file. Choose **Reload** to check it again.

Gitify stores accounts and credentials separately. Check your filters for private repository names before sharing the file.

The [configuration guide](https://github.com/gitify-app/gitify/blob/main/CONFIGURATION.md) explains how to find and validate the file from a script or coding agent.
