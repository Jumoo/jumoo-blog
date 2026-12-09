---
title: Two new uSync packages - TreeBranch and Portal
date: 2026-12-31 00:00:00 # PLACEHOLDER: set the publish date before merging
tags:
  - uSync
  - Umbraco
---

We've been building two new packages that sit alongside uSync. **uSync.TreeBranch** makes a development site follow the git branch it's running from, and **uSync.Portal** puts all your Umbraco sites on one dashboard.

Both are early. They're on NuGet as pre-releases, and both are open source, so you can see exactly what they do before you try them.

# uSync.TreeBranch

## The problem

uSync keeps your site's settings and content as files, so they can go in git with the code. That works well until you have more than one branch on the go.

Switch branch, and the files change but the database doesn't, so you have to remember to run an import. Work on two branches at once with git worktrees (and if you've got a couple of AI coding sessions running side by side, you are) and it gets worse. Every worktree wants its own database, its own ports and the media folder, or they trip over each other.

We kept setting this up by hand. So we stopped.

## What it does

TreeBranch makes an Umbraco development site aware of the git checkout it runs from. When the site starts:

- **Imports when the commit changes.** It compares the current commit with the last one imported into this database. If they differ, uSync imports. A plain restart doesn't. If the uSync folder has uncommitted changes it skips the import, because those are normally exports you've just made.
- **A database per worktree.** A new worktree gets a copy of the main checkout's database. SQLite is copied with SQLite's own backup API, so it's safe while the main site is running. SQL Server gets a `BACKUP`/`RESTORE` copy under a new name.
- **Ports per worktree.** Each worktree gets its own https/http pair, and the same pair every time, so two sites never fight over a port.
- **Shared media and local settings.** Worktree sites serve media from the main checkout, and read the gitignored settings files (like `appsettings.Local.json`) from there too.
- **Tidying up.** SQL Server databases left behind by worktrees that git no longer knows about are dropped.

There's an optional **database per branch** too, so switching branch switches database. That one's off by default.

The setup is the package. There's nothing to add to `appsettings.json` or `Program.cs`, and it doesn't write to either. It does nothing at all unless the site is a development site, so a site deployed from a git clone, or run locally in Production mode, is left alone.

_One thing to know before you add it: the first time it starts, uSync imports everything from the uSync folder, so the database matches the files on the branch. If your team doesn't commit its uSync files, expect the database to be put back to what the files say._

## Getting it

TreeBranch needs Umbraco 17.3+, uSync 17.5+ and .NET 10. The latest pre-release is 17.0.0-alpha03.

<pre class="nuget">
dotnet add package uSync.TreeBranch --prerelease
</pre>

It's experimental. Test it on your own setup before you rely on it. The [README on GitHub](https://github.com/Jumoo/uSync.TreeBranch) covers every setting, and how to sort out the `SortOrder` merge conflicts you get when two branches add a child to the same document type.

# uSync.Portal

## The problem

If you look after more than a handful of Umbraco sites, the routine jobs mean a lot of logging in. Rebuild an index here, read the logs there, run a uSync import on staging, kick off a deploy in GitHub. Each one is a different backoffice, or a different tab.

## What it does

uSync.Portal is one dashboard for all of them. You list your sites in a config file, and the portal shows each one's status, version and health, with a tab for each job:

![The uSync.Portal dashboard, with a list of sites down the left and the Info tab for one site showing its server details, installed packages and the result of uSync's startup import](/images/2026/usync-portal-dashboard.png)

- **Indexes and cache.** See your Examine indexes and rebuild any of them, or rebuild the published content cache.
- **Logs and health checks.** Search the log, and run Umbraco's health checks.
- **uSync.** Run reports, imports and exports, and follow them as they run.
- **Publisher.** If the sites have uSync.Complete, push and pull content, media and settings between them.
- **Deploys.** See whether a site is running the head of its branch, how far behind it is, and start a deploy or promote one branch to another, through GitHub Actions or Azure DevOps.

There's an IIS tab too, if the portal runs on the same Windows server as the sites.

It's a standalone ASP.NET Core site, not an Umbraco package. It signs in to each Umbraco site as an API user, and each site's secret stays on the portal's server, never in the browser. Everything that changes a site is written to the portal's log with who did it.

It's built for Umbraco v17+ sites, though you can list any web site and get its status.

## Getting it

The portal comes as a `dotnet new` template, and needs the .NET 10 SDK:

<pre class="nuget">
dotnet new install uSync.Portal.Templates@0.1.0-alpha
dotnet new usync-portal -n MyPortal
</pre>

The first pre-release, 0.1.0-alpha, is out now. It's an alpha in the real sense. Settings may change between releases, so point it at test sites first.

For the Deploy tab, each Umbraco site also needs a small agent package so it can tell the portal which commit it's running:

<pre class="nuget">
dotnet add package uSync.Portal.Umbraco.Agent --prerelease
</pre>

The [portal docs](https://portal.jumoo.co.uk) cover setting up sites, sign-in (Entra ID, Google, GitHub or any OpenID Connect provider), deploys and hosting. The source is on [GitHub](https://github.com/Jumoo/uSync.Portal) under the MPL-2.0 licence.

# What's next

Neither has a stable release yet, and we honestly don't know yet which bits people will use most. If you try either one, tell us how it goes in the [TreeBranch](https://github.com/Jumoo/uSync.TreeBranch/issues) or [Portal](https://github.com/Jumoo/uSync.Portal/issues) issues.
