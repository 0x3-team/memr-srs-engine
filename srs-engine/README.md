# Memr flashcard engine

This is the corresponding source of the flashcard engine that the hosted Memr
application runs. The engine runs Anki 26.09.3 (the official `anki==26.9.3`
package) unmodified. It is published so that users of the hosted service can
obtain the source of the engine they are using. The rest of Memr is a separate
product and is not part of this source.

## Licence

Copyright (C) 2026 Human Insight LLC.

The engine is free software under the GNU Affero General Public License,
version 3 or later (`AGPL-3.0-or-later`). The complete licence text is in
`LICENSE`; the copyright and attribution summary is in `NOTICE`.

The engine embeds Anki 26.09.3 unmodified (AGPL-3.0-or-later, with
contributed portions under BSD-3-Clause) and its pinned Python dependency
closure. `licenses/` preserves every third-party notice that ships with the
container image:

| Path | Covers |
| --- | --- |
| `licenses/anki-26.9.3/` | Anki `LICENSE` and `CONTRIBUTORS` |
| `licenses/fsrs-6.6.2/` | FSRS, compiled into Anki's wheel (BSD-3-Clause) |
| `licenses/python-zstandard-0.25.0.LICENSE.txt` | python-zstandard (BSD) |
| `licenses/zstd-1.5.7.LICENSE.txt` | bundled zstd (BSD terms) |

Redistribution must retain the python-zstandard and bundled zstd copyright,
conditions and disclaimers: ship those two files with installer, source and
binary distributions that include the dependency. Do not use upstream names
as product endorsements. The bundled zstd source offers BSD or GPLv2; the
preserved notice documents the BSD terms.

## Bundle layout

`srs-engine/` (the engine, its container build and its licences) and
`shared/srs/contract/` (the operation catalogue the engine loads, and the
modules that generate it), plus `README.md`, `LICENSE`, `NOTICE` and
`SOURCES.md` (the engine source id, the Memr commit and the upstream location
of every pinned package) at the top level, and `dependency-sources/` (upstream
source archives of the pinned packages) when present.

## Build

From the bundle root:

```sh
docker build -f srs-engine/Dockerfile.cloud -t memr-srs-engine .
```

## Ids and tags

Each published revision is tagged `engine-<id>`, where `<id>` is the first 12
hex characters of the SHA-256 over the engine files in this bundle (every file
under `srs-engine/` and `shared/srs/contract/`, each fed to the hash as
`path`, NUL, bytes, NUL, in sorted path order). The hosted Memr application
links the id it runs.

## Disclaimer

Anki is a trademark of Anki Software, LLC. Memr is not affiliated with or
endorsed by Anki Software, LLC.
