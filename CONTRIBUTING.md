# Contributing to this tap

This repository packages Bernstein for Homebrew. Runtime behavior belongs in the [Bernstein repository](https://github.com/sipyourdrink-ltd/bernstein); report a formula or installation problem here.

## Formula changes

Check existing pull requests before editing [Formula/bernstein.rb](Formula/bernstein.rb). The source URL and SHA-256 follow an existing public Bernstein release. Include the exact release, source archive URL and independently calculated checksum in a proposed update. Do not substitute an unpublished branch for a release.

The formula deliberately resolves transitive Python dependencies during installation. The top-level Bernstein archive is pinned and hash-checked; this is not a completely locked dependency closure.

Use the [documented install path](README.md#install) on a disposable Homebrew installation when available. Record the operating system, architecture, Homebrew version, installed Bernstein version and the exact command/output you checked. The formula's own test checks `bernstein --version`. If native installation was not run, say so; a matching source checksum is a different result.

## Pull requests and reports

Keep a change focused and describe why it is needed. Include any installation or rollback limits you observed. Do not attach private paths, environment dumps or credentials. For a sensitive Bernstein issue, follow its [security policy](https://github.com/sipyourdrink-ltd/bernstein/blob/main/SECURITY.md).

Respect the person reviewing the change and preserve the [Apache-2.0 license](LICENSE) and existing notices.
