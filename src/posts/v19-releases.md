---
title: v19 Package Releases
date: 2026-12-10 11:15:00
tags:
  - uSync
  - translations
  - Umbraco
---

Umbraco 19 is out today (10th December 2026), and so are the v19 versions of our packages.

These releases are mostly about getting everything you have on v18 running on Umbraco 19 and .NET 11. New features still go on v17 first and come forward from there. The exception is Translation Manager, which needed work for the editors Umbraco 19 changes, like the new single URL picker. The [Translation Manager release notes](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/releases/tag/v19.0.0) have the full list.

## Our v19 releases

- [uSync 19.0.0](https://github.com/Jumoo/uSync/releases/tag/v19.0.0)
- [uSync.Complete 19.0.0](https://github.com/Jumoo/uSync.Complete.Issues/releases/tag/v19.0.0)
- [uSync.Forms 19.0.0](https://github.com/Jumoo/uSync.Forms/releases/tag/v19.0.0)
- [uSync.Umbraco.Commerce 19.0.0](https://github.com/Jumoo/uSync.Umbraco.Commerce/releases/tag/v19.0.0)
- [uSync.Engage 19.0.0](https://github.com/Jumoo/uSync.Engage/releases/tag/v19.0.0)
- [uSync.AI 19.0.0](https://github.com/Jumoo/uSync.AI/releases/tag/v19.0.0)
- [uSync.Automate 19.0.0](https://github.com/Jumoo/uSync.Automate/releases/tag/v19.0.0)
- [Translation Manager 19.0.1](https://github.com/Jumoo/Jumoo.TranslationManager.Issues/releases/tag/v19.0.1)
- [Translation Manager Automate 19.0.0](https://github.com/Jumoo/Jumoo.TranslationManager.Automate/releases/tag/v19.0.0)
- [Maintenance Mode 19.0.0](https://github.com/Jumoo/Our.Umbraco.MaintenanceMode/releases/tag/v19.0.0)
- [Linked Pages 19.0.0](https://github.com/Jumoo/Our.Umbraco.LinkedPages/releases/tag/v19.0.0)

### Translation connectors

All our Translation Manager connectors have a 19.0.0 release too:

- [AI Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.AI/19.0.0)\
  _Supports: OpenAI, Azure OpenAI, Azure AI Foundry, GitHub Models, Ollama, Google Gemini and Anthropic Claude._
- [Umbraco AI Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.UmbracoAi/19.0.0)
- [DeepL Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.DeepL/19.0.0)
- [Google Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.Google/19.0.0)
- [Microsoft Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.Microsoft/19.0.0)
- [Crowdin Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.Crowdin/19.0.0)
- [LanguageWire Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.LanguageWire/19.0.0)
- [GlobalLink Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.GlobalLink/19.0.0)
- [CSV Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.CSV/19.0.0)
- [XLIFF Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.Xliff/19.0.0)
- [Passthrough Connector](https://www.nuget.org/packages/Jumoo.TranslationManager.Passthrough/19.0.0)

Translation Manager comes with the AI, DeepL, Google, Microsoft, XLIFF and Passthrough connectors built in. Install 19.0.1, which includes the 19.0.0 versions of those connectors.

_You can see the latest version of every package on [releases.jumoo.co.uk](https://releases.jumoo.co.uk)._

## Licences

Your v17 licence works with v19. v17 licences cover every version of our packages up to v20, so there's nothing to buy. See [licences](https://docs.jumoo.co.uk/licences) for the details.

## v19 is short-term support

Umbraco 19 is a short-term support (STS) release. We'll fix bugs on v19 until Umbraco 20 ships on 24th June 2027, and security issues until 10th December 2027. If you want to stay put on one version for longer, use v17. It's the long-term support (LTS) release, and it's where we write new features first. The [support lifecycles](https://docs.jumoo.co.uk/SupportLifecycles) page has the dates for every version.

## Upgrading

Update Umbraco and our packages to 19 together. If you run uSync.Complete and Translation Manager on the same site, update both at once, because they share the Jumoo.Processing library.

<pre class="nuget">
dotnet add package uSync.Complete --version 19.0.0
</pre>

As with any major upgrade, we'd recommend clearing out your uSync folder after upgrading and running a fresh export, so your files all come from uSync 19.

[The documentation](https://docs.jumoo.co.uk) has been updated for v19. If anything breaks, let us know on GitHub.
