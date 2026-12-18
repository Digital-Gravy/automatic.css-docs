---
title: "Update fails: “Download failed. Forbidden.”"
sidebar_label: "Update Fails: Forbidden"
sidebar_position: 16
---

On some hosts, updating Automatic.css stops with this message:

> Download failed. Forbidden.

It shows up wherever you update: on **Dashboard → Updates**, on the **Plugins** page, in MainWP or with `wp plugin update`. The license is active and WordPress offers the update. Only the download fails.

Your license and your site are fine. The cause is a gap in older Automatic.css versions, fixed in **4.0.5**. Sites on affected hosts need to install one update by hand. After that, updates install automatically again.

## Why this happens {#why-this-happens}

automaticcss.com is protected by Cloudflare. Cloudflare checks every request and blocks requests it takes for bots. Requests from server addresses with a poor reputation are the ones it blocks most often. Cloud hosts such as AWS Lightsail share their addresses between many customers, so their requests often have a poor reputation. A blocked request gets the answer **403 Forbidden**.

So that our own requests get through, Automatic.css marks them and Cloudflare lets marked requests pass. Updating a plugin takes two steps:

1. **Check for updates.** Automatic.css asks automaticcss.com whether a new version exists. This request has always been marked, so it gets through and WordPress shows the update.
2. **Download the update.** WordPress itself downloads the ZIP file. Before 4.0.5, Automatic.css did not mark this request. 4.0.3 and 4.0.4 marked it only for a form of the download link that automaticcss.com does not use, so the download still went out unmarked. Cloudflare blocked it on affected hosts, and WordPress showed “Download failed. Forbidden.”

Since 4.0.5, Automatic.css marks the download as well.

## Why the fix doesn't install itself {#why-the-fix-doesnt-install-itself}

The download is made by the version installed on your site, not by the new one. While your site runs a version older than 4.0.5, the download of every update stays unmarked, including the download of 4.0.5 itself. On an affected host, you therefore need to install the update by hand once.

## Fix it: install the update by hand {#fix-it}

1. Download the latest Automatic.css ZIP from your [account](https://automaticcss.com/account).
2. In WordPress, go to **Plugins → Add New Plugin** and click **Upload Plugin**.
3. Choose the ZIP file and click **Install Now**.
4. WordPress tells you that Automatic.css is already installed. Click **Replace current with uploaded**.

Your settings and your license stay as they are.

If you manage your sites with WP-CLI, upload the ZIP to the server and run:

```bash
wp plugin install /path/to/automatic-css.zip --force
```

From then on, updates install automatically again.

## Still “Forbidden” after the update? {#still-forbidden}

If the download still fails on 4.0.5 or later, post in the [bug reports category of the community](https://community.automaticcss.com/c/bug-reports-acss/). Include the full error message. If the message names a Cloudflare Ray ID, include that ID as well: it lets us find the blocked request.

If the license won't activate either, check the [Activity Log](activity-log.md). It records failed license requests together with the Cloudflare Ray ID.
