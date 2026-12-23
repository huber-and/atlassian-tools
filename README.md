# Atlassian Tools

[![Maven Central](https://img.shields.io/maven-central/v/io.github.huber-and.atlassian/wiki-client?label=Maven%20Central)](https://mvnrepository.com/artifact/io.github.huber-and.atlassian/wiki-client)
[![Build](https://img.shields.io/github/actions/workflow/status/huber-and/atlassian-tools/build.yml?branch=main&label=build)](https://github.com/huber-and/atlassian-tools/actions/workflows/build.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![Java](https://img.shields.io/badge/Java-21%2B-orange)](https://adoptium.net/)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/huber-and/atlassian-tools/badge)](https://scorecard.dev/viewer/?uri=github.com/huber-and/atlassian-tools)

> [!IMPORTANT]
> **The publisher, the Maven plugin and the CLI have moved to
> [docs-publisher](https://github.com/huber-and/docs-publisher)**, where input and output are
> pluggable (Antora in; Confluence and XWiki out). The reasons are recorded in
> [ADR-9](https://huber-and.github.io/atlassian-tools/docs/main/09_09_migration_to_docs_publisher.html).
>
> | Old (`io.github.huber-and.atlassian`) | New (`io.github.huber-and.docs`) |
> |---|---|
> | `wiki-publisher` | `docs-publisher-core` + `input-antora` + `output-confluence` |
> | `atlassian-maven-plugin` (goal `atlassian:publish`) | `docs-maven-plugin` (goal `docs:publish`) |
> | `atlassian-cli` | `docs-cli` |
>
> Further changes: the mapper element `<spaceKey>` becomes `<space>` (the old name is still
> accepted), `atlassian.*` properties become `docs.*`, and the Jira settings are now output options.
> Existing Confluence pages are not republished — the content-hash keys are unchanged.
> The last release of these three artifacts here, 0.4.0, consists of relocation POMs pointing to the
> new coordinates.

Java tools for Atlassian products. The core is `wiki-client`, a typed, generated Java client for
the Confluence Cloud REST API — the client docs-publisher's Confluence output is built on.

## Same source, every target

This project's own architecture documentation is written once in AsciiDoc and published to three
places — to the two wikis by the publisher, which now lives in
[docs-publisher](https://github.com/huber-and/docs-publisher). Chapter 5 in all of them, side by side:

| Antora site | Confluence | XWiki |
| :---: | :---: | :---: |
| [![Chapter 5 of the architecture documentation on the generated Antora site](.github/images/antora-site.png)](https://huber-and.github.io/atlassian-tools) | [![The same chapter published as a Confluence page, with the page tree in the sidebar](.github/images/confluence-space.png)](https://the-hubers.atlassian.net/wiki/spaces/AT/pages/65437698/Architecture) | [![The same chapter published as an XWiki page, with the page tree in the navigation panel](.github/images/xwiki.png)](https://huber-and.cloud.xwiki.com/xwiki/bin/view/atlassian-tools/Architecture/) |
| **[Open the site →](https://huber-and.github.io/atlassian-tools)** | **[Open it in Confluence →](https://the-hubers.atlassian.net/wiki/spaces/AT/pages/65437698/Architecture)** | **[Open it in XWiki →](https://huber-and.cloud.xwiki.com/xwiki/bin/view/atlassian-tools/Architecture/)** |

In both wikis, navigation becomes a page tree, internal links keep working — and pages whose content
has not changed are left untouched, so the page history stays readable.

### Writing the documentation

Publishing to Confluence means the documentation lives in the wiki next to the manually written
pages, and the wiki search finds both. To read and correct the AsciiDoc source before it gets
there, without a site build for every review round, use
[Antora Studio](https://github.com/huber-and/antora-studio): a desktop app that opens the Antora
playbook and renders each page live as you edit it.

## Project Modules

### 1. `wiki-client`
**Confluence REST API Client**
A strongly-typed, auto-generated Java client for the Confluence Cloud REST API (v2).
- **Package**: `net.atlassian.wiki.rest`
- **Features**:
  - Full coverage of Confluence V2 API.
  - Specialized support for attachment management (V1 API).
  - Built with **Java 21** and **Jakarta EE**.
  - Powered by **Apache HttpClient 5**.

### 2. `architecture-docs`
**Architecture Documentation** — 📖 [read the site](https://huber-and.github.io/atlassian-tools) · 🔗 [see it published in Confluence](https://the-hubers.atlassian.net/wiki/spaces/AT/pages/65437698/Architecture) · 🔗 [and in XWiki](https://huber-and.cloud.xwiki.com/xwiki/bin/view/atlassian-tools/Architecture/)
The architecture documentation of this project, written in AsciiDoc following the
[arc42](https://arc42.org/) template, built into an Antora site and published to Confluence and XWiki.
It is published with `docs-maven-plugin` from docs-publisher.
- Build the site: `mvn -pl architecture-docs clean compile`
- Publish to Confluence: `mvn -pl architecture-docs clean compile docs:publish`
- Published on push to GitHub Pages by `.github/workflows/pages.yml`, to Confluence by `.github/workflows/confluence.yml` and to XWiki by `.github/workflows/xwiki.yml`

### Moved: `wiki-publisher`, `maven-plugin`, `cli`
These modules are no longer in this repository. Documentation, issues and new releases:
[docs-publisher](https://github.com/huber-and/docs-publisher) ·
[architecture](https://huber-and.github.io/docs-publisher).

## Requirements

- **Java**: JDK 21 or later
- **Maven**: 3.9 or later

## Installation & Usage

`wiki-client` is available on Maven Central.

### Using the Client Library

Add the dependency to your project:

```xml
<dependency>
    <groupId>io.github.huber-and.atlassian</groupId>
    <artifactId>wiki-client</artifactId>
    <version>${atlassian-tools.version}</version>
</dependency>
```

### Using the Publisher, Maven Plugin or CLI

See [docs-publisher](https://github.com/huber-and/docs-publisher) for the current coordinates,
configuration and the CLI launcher. The coordinates mapping is at the top of this README.

## Building from Source

To build the entire project locally:

```bash
mvn clean install
```

To build a specific module:

```bash
mvn -pl wiki-client clean install
```

## Thanks

Many thanks to the companies that provide the wikis this project publishes its documentation to, free
of charge:

- [Atlassian](https://www.atlassian.com/) for the
  [Confluence site](https://the-hubers.atlassian.net/wiki/spaces/AT/pages/65437698/Architecture)
- [XWiki](https://www.xwiki.com/) for the
  [XWiki instance](https://huber-and.cloud.xwiki.com/xwiki/bin/view/atlassian-tools/Architecture/)

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.
