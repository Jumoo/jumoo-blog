---
title: The end of v13 support
date: 2026-12-14 12:00:00
tags:
  - uSync
  - translations
  - Umbraco
---

Umbraco 13 reaches [end of life](https://umbraco.com/products/knowledge-center/long-term-support-and-end-of-life/) today (14th December 2026), and so do the v13 versions of uSync, uSync.Complete and Translation Manager.

From today we won't release anything else for v13. That includes security fixes.

## The last v13 releases

- [uSync 13.4.0](https://github.com/Jumoo/uSync/releases/tag/v13.4.0), released on 10th December
- [uSync.Complete 13.4.0](https://www.nuget.org/packages/uSync.Complete/13.4.0), released on 10th December
- [Translation Manager 13.2.23](https://www.nuget.org/packages/Jumoo.TranslationManager/13.2.23)

They stay on NuGet, and your v13 sites will keep running. Nothing switches off. But if a bug or a security issue turns up in them now, it won't get fixed.

## Where to go next

Umbraco 17 is the current long-term support (LTS) release. Our v17 packages get bug fixes until November 2027 and security fixes until November 2028. For most v13 sites, that's the one to move to.

Umbraco 19 is the current short-term support (STS) release, if you want the newest version. Its support ends in December 2027, so you'll be upgrading again sooner.

Skip v18. It froze when Umbraco 19 came out on 10th December, gets only security fixes now, and reaches end of life in June 2027.

The [support lifecycles page](https://docs.jumoo.co.uk/SupportLifecycles) has every date.

## Upgrading

Get to the latest v13 versions of Umbraco and our packages first, then upgrade. Umbraco's own v17 migrations expect this.

- **Translation Manager.** Your sets, jobs and settings come across with the site, but the connector package names changed in v17. The [upgrading from Umbraco 13](https://docs.jumoo.co.uk/tm/getStarted/upgradeFrom13) guide lists what to swap.
- **uSync.** A v13 site with no Nested Content or Grid usually upgrades in place. If you still have either, [uSync.Migrations](https://docs.jumoo.co.uk/usync/uSync/guides/migrations) can move them to the Block List and Block Grid.

## Licences

A v13 project licence covers Umbraco 8 to 16, so moving to v17 means buying an upgrade from the [uSync.Complete](https://jumoo.co.uk/usync/buy/) or [Translation Manager](https://jumoo.co.uk/translate/buy/) buy page. Subscription and agency licences work on every version while they're active, so there's nothing to buy. The [licences page](https://docs.jumoo.co.uk/licences) has the detail.

If you're not sure where your site stands, email us at [info@jumoo.co.uk](mailto:info@jumoo.co.uk).
