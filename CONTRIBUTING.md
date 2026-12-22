# Contributing

Thanks for looking. Issues, questions and pull requests are all welcome — including "this does not
work for my Antora setup", which is the most useful kind of report for a project this young.

## Building

```bash
./mvnw clean install
```

Requirements: **JDK 21** and **Maven 3.9.2** or later (the Maven floor comes from the release
tooling, not from the code). Node and Antora are downloaded into the build by
`frontend-maven-plugin` where they are needed — no global installation required.

The reactor has one module with code:

| Module | What it is |
| :--- | :--- |
| `wiki-client` | the Confluence HTTP API, nothing about documentation |
| `architecture-docs` | the arc42 documentation of this project |
| `wiki-publisher`, `maven-plugin`, `cli` | relocation POMs, moved to [docs-publisher](https://github.com/huber-and/docs-publisher) |

Changes to the publisher, the Maven plugin or the CLI belong in docs-publisher.

## Tests

New hand-written functionality gets a test in the same pull request. The generated client has no
tests of its own; the Confluence output of docs-publisher exercises it.

## Code style

* Tabs for indentation, matching the surrounding code.
* `final` on locals and parameters where it fits the existing style.
* Javadoc on every public type and method. Explain *why*, not *what* — the signature already says
  what.
* Apache 2.0 licence header in every new source file; copy it from a neighbouring file.
* SLF4J with parameterised messages, and the log levels carry meaning: `info` for what happened to
  the space, `debug` for diagnostic detail, `warn` for skipped-but-continued, `error` for a failed
  unit of work.
* Never log credentials, and do not add a CLI property to a parameter that carries one. See
  `SECURITY.md` for why.

## Two things that will surprise you

**The OpenAPI specification is patched.** `wiki-client` is generated from
`src/main/openapi/ConfluenceV2.json`, and that file is *not* upstream verbatim. After refreshing it
from Atlassian, four `likes/count` response schemas need their title changed from `Integer` to
`Count`, otherwise the generator emits a model class that clashes with `java.lang.Integer` and the
build does not compile. The `wiki-client` README documents the exact change.

**The documentation publishes itself.** `architecture-docs` holds this project's arc42
documentation, which is built with Antora and published to Confluence with `docs-maven-plugin`. To see it locally:

```bash
./mvnw -pl architecture-docs clean compile
```

The site lands in `architecture-docs/target/docs`. If you change behaviour that shows up in the
published output, please update the corresponding chapter in the same pull request.

## Pull requests

`main` accepts direct pushes from the maintainer, but pull requests are the way to contribute.
Nothing fancy is required:

* one topic per pull request, so it can be reviewed and reverted on its own,
* `./mvnw clean install` green before you open it,
* commit messages in the imperative mood, first line under about 72 characters, and a body that
  explains the reasoning when the change is not obvious.

CI runs the build and CodeQL on every pull request. Force pushes to `main` and moving existing tags
are blocked by rulesets — released tags stay immutable, because they identify the code behind a
signed artifact on Maven Central.
