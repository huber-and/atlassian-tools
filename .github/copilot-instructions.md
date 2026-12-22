# Copilot Instructions

## Build & Test

```bash
# Full build (all modules)
mvn clean install

# Single module
mvn -pl wiki-client clean install

# Architecture documentation (Antora site in architecture-docs/target/docs)
mvn -pl architecture-docs clean compile

# Release build (no SNAPSHOTs allowed)
mvn clean enforcer:enforce package -Prelease -Drevision=X.Y.Z -Dchangelist=
```

## Architecture

Maven project (`groupId: io.github.huber-and.atlassian`). `wiki-client` is the only module with code.
`architecture-docs` holds the documentation and is excluded from Central publishing.
The publisher, its Maven plugin and its CLI moved to
[docs-publisher](https://github.com/huber-and/docs-publisher), which consumes `wiki-client` from
Maven Central.

### `wiki-client`
- Contains the **Confluence REST API client**.
- The **V2 API** (`net.atlassian.wiki.rest.v2`) is **auto-generated** at build time from `src/main/openapi/ConfluenceV2.json` using the OpenAPI Generator Maven plugin (generator: `java`, library: `apache-httpclient`). **Do not edit generated sources** under `target/generated-sources/`.
- The **V1 API** (`net.atlassian.wiki.rest.v1`) (used only for attachment uploads) is manually maintained in `src/main/java`. V2 has **no** endpoint for creating attachments (tracked as CONFCLOUD-77196, *Future Consideration*, no ETA as of July 2026), so the upload must stay on V1; the V1 operation is not deprecated. The upload requires an `X-Atlassian-Token: nocheck` header.
- `src/main/openapi/ConfluenceV2.json` is a **patched** copy of the upstream spec — see "Updating the OpenAPI spec" in `wiki-client/README.md` before replacing it.

## Key Conventions

### Package structure
| Module | Package |
|---|---|
| `wiki-client` (generated) | `net.atlassian.wiki.rest`, `net.atlassian.wiki.rest.v2` |
| `wiki-client` (hand-written) | `net.atlassian.wiki.rest.v1` |

### Code style
- **Java 21**, **Jakarta EE** (not `javax`).
- **Few dependencies**: `wiki-client` uses only Apache HttpClient 5, Jackson and the Jakarta annotations. Everything it declares ends up on the classpath of its consumers, so do not add Lombok, a logging binding or utility libraries.
- **No logging**: `wiki-client` reports errors as exceptions and leaves logging to its consumer.
- Every public class and method has a **Javadoc comment**. Add Javadoc when creating new public API.
- Every source file carries the **Apache License 2.0** header (copy from any existing file).

### Version management
- Version follows the Maven CI-friendly pattern: `${revision}${changelist}` in the root POM. The version in the root POM is the next development version.
- The `architecture-docs` module is excluded from Maven Central publishing via `<excludeArtifacts>` in the `central-publishing-maven-plugin`.
