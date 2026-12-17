# Documentation

The documentation has four parts, and each owns one kind of fact.

- **Learn** is [Engine-Overview](Engine-Overview). It names the problems the engine solves, then teaches each concept once in the order they build on each other. It is the home of every explanation.
- **Quick starts** are [Quickstart-Server](Quickstart-Server), [Quickstart-Training](Quickstart-Training), [Quickstart-Conductor](Quickstart-Conductor), [Quickstart-Dashboard](Quickstart-Dashboard) and [Quickstart-Plugins](Quickstart-Plugins). Each one is the shortest path from install to working code for one mode of use.
- **Guides** are the Guide pages, one per task.
- **Reference** is [Reference-Index](Reference-Index). It has one entry per public export, written by hand from the source.

[Glossary](Glossary) fixes the sense of each term. A fact lives in exactly one place: Learn owns the explanation, Reference owns the interface, and a Guide links to both instead of restating them.

## Quick starts

| Mode | Page |
| --- | --- |
| Run the game server | [Run the server](Quickstart-Server) |
| Train agents with the ML stack | [Train an agent](Quickstart-Training) |
| Run the conductor or a soak | [Run the conductor](Quickstart-Conductor) |
| Watch or drive the dashboard | [Use the dashboard](Quickstart-Dashboard) |
| Write or run plugins | [Use plugins](Quickstart-Plugins) |

## Guides

| Task | Page |
| --- | --- |
| Customize the world | [Customize the world](Guide-Customize-The-World) |
| Configure the server | [Configure the server](Guide-Configure-The-Server) |
| Add a mode | [Add a mode](Guide-Add-A-Mode) |
| Train with a reward formula | [Train with a reward formula](Guide-Train-With-A-Reward-Formula) |
| Replay a run | [Replay a run](Guide-Replay-A-Run) |
| Compare agents at equal cost | [Compare agents at equal cost](Guide-Equal-Cost-Replay) |
| Upgrade from 0.x | [Upgrade to 1.0](Upgrade-to-1.0) |

## How these docs relate to the repository

These pages moved out of the main repository on 2026-12-09. The repository keeps the README landing page, the contributor files GitHub surfaces (CONTRIBUTING, SECURITY, CODE_OF_CONDUCT), and the plugin contract beside the plugin code. Everything a reader needs beyond that lives here.

The wiki is a separate git repository, so a docs change is a wiki commit, not a pull request. Before pushing, check the links: every `[[Page]]` and every relative link must resolve to a page or anchor in this repository. The repository's Docs Check workflow still covers the files left there: codespell, an offline link check and a README render.

## Keeping the wiki current

A release updates every page that states a fact: the quick starts (commands and ports), Operations (environment table and release history), the Reference pages (exports and signatures), Glossary (terms), Roadmap-to-1.0 (features only) and the release plan. Keep one plan page, `<version>-plan.md`, and delete the previous one in the same push; older records stay in the wiki repository's git history. Home and index list every page, so update both when a page is added or removed. Push directly to the wiki repository as killerboyyy777-agent. No pull request. Keep environment, machine and harness details out of these public pages.
