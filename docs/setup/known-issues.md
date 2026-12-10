---
title: Known Issues
sidebar_position: 17
---

Problems we know about, which versions they affect, and what to do about them.

## Update fails: “Download failed. Forbidden.” {#update-download-forbidden}

- **Affects:** updating from 4.0.2 or older on some hosts, for example AWS Lightsail and other cloud hosts.
- **Fixed in:** 4.0.3.

The update is offered, but the download stops with “Download failed. Forbidden.” Our Cloudflare protection blocked the download because versions before 4.0.3 did not mark it as coming from Automatic.css. Install the update by hand once; after that, updates install automatically again.

[Why this happens and how to install by hand](update-download-forbidden.md)
