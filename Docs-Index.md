# Documentation index

The documentation has four kinds, and each owns one kind of fact.

- **Concepts** are [Engine-Overview](Engine-Overview). It names the problems the engine solves, then teaches each concept once in the order they build on each other. It is the home of every explanation.
- **Quickstarts** are the pages prefixed `Quickstart-`, listed on [Getting-Started](Getting-Started). Each one is the shortest path from install to working code for one mode of use.
- **Guides** are the task pages, indexed on [Guides](Guides). Each one covers one job from a working setup to a checked result.
- **Reference** is [Reference-Index](Reference-Index). It has one entry per public export, written by hand from the source.

[Glossary](Glossary) fixes the sense of each term. A fact lives in exactly one place: Concepts owns the explanation, Reference owns the interface, and a Guide links to both instead of restating them.

[Operations](Operations) covers running and shipping the server, and [Roadmap-to-1.0](Roadmap-to-1.0) carries the feature plan. [index](index) lists every page.

## How these docs relate to the repository

The documentation lives in this wiki. The main repository keeps the README landing page, the contributor files GitHub surfaces (CONTRIBUTING, SECURITY, CODE_OF_CONDUCT), and the plugin contract beside the plugin code.

The wiki is a separate git repository, so a docs change is a wiki commit, not a pull request. Before pushing, check the links: every wiki link and every relative link must resolve to a page or anchor in this repository. The repository's Docs Check workflow still covers the files left there: codespell, an offline link check and a README render.

## Keeping the wiki current

A release updates every page that states a fact: the quickstarts (commands and ports), Operations (environment table), the Reference pages (exports and signatures), Glossary (terms) and Roadmap-to-1.0 (features only). Do not add a page per released version: the Roadmap page carries the plan, and older records stay in this repository's git history. Home, index and the sidebar list the pages, so update them when a page is added or removed. Push directly to the wiki repository. No pull request. Keep environment, machine and harness details out of these public pages.
