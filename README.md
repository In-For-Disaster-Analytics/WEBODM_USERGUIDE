# WebODM User Guide

A MkDocs site for researchers and students who process drone imagery with the TACC/DSO deployment of WebODM. Processing runs on TACC's Lonestar6 system through Tapis. The guide follows the jobs a researcher does, in order: sign in and set up HPC access, set up a run, watch it, recover from a failure, edit and re-run, use the outputs, share, and get help.

Generic WebODM features (projects, image upload, general processing options) are linked to the upstream documentation at https://docs.webodm.org rather than copied.

## Status

Draft. The pages describe the current code on the `ux/release-2` branch of the WebODM fork. Items that depend on Release 2 work still being built carry an HTML comment in this form:

```
<!-- VERIFY-R2: <what to check against the final build> -->
```

Resolve every `VERIFY-R2` marker before publishing. Search for them with `grep -rn "VERIFY-R2" docs/`.

## Local preview

Use Python 3.11 or newer:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdocs serve
```

Open the address that MkDocs prints. Changes reload automatically.

## Build and check

```sh
mkdocs build --strict
```

`--strict` makes warnings, such as a missing nav target or a broken relative link, fail the build. Generated output goes to `site/`, which Git ignores.

## Publishing

The site is published with GitHub Pages from the `gh-pages` branch:

```sh
mkdocs gh-deploy
```

Do not publish until the rules below are met and the owner has approved the release.

## Rules for every page

- Every procedure is checked against the deployed WebODM release before publishing. Walk through each numbered step in the running application and record the release and the date in the commit message.
- Quote UI labels exactly as they appear in the application.
- Describe only behaviour that exists in the code. If a feature is planned, say so with a `VERIFY-R2` marker and do not present it as current.
- Do not mention security issues, internal hostnames, admin-only pages, or personal email addresses. The only support contact is `dso@tacc.utexas.edu`.
- Link between pages with relative `.md` links, and keep every page listed in `mkdocs.yml`.
