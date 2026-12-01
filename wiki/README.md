# Compy Wiki Sources

This directory holds the editable documentation from the
[Compy development wiki](https://compy-docs-dev.educationmatters.ch).

- `wiki-sync/pages/` holds article and template sources in their original
  wikitext.
- `wiki-sync/files/` holds uploaded images and other files.
- `wiki-sync/system/` holds captured read-only technical pages.
- `wiki-sync/baseline.json` records page revisions, file metadata, and hashes
  used to detect changes since the last synchronization.
- `wiki-sync/new-pages.json` records staged article creations.

Edit the wikitext directly. Keep explanations, examples, images, tables, and
source credits as authored content. Structured API templates provide the
separate contract information.

Capture a snapshot with `wiki-reference fetch`, reconcile local and wiki
edits with `wiki-sync reimport`, and publish with `wiki-sync-publish`, which
reads back each saved change. The [synchronization guide][sync] documents
these steps. There is no single command that performs this whole sequence.
If a page or upload you plan to publish has changed on the wiki, reimport a
fresh snapshot and reconcile the differences before publishing it.

The [reference builder][book], `wiki-reference build-editions`, generates
both books from the captured wiki. It reads `Module index` for the hierarchy
and `Compy Docs:Reference build profile` for the scope.

[sync]: https://git.baldvin.net/educationmatters/compy-project/src/branch/main/src/wiki-sync/README.md
[book]: https://git.baldvin.net/educationmatters/compy-project/src/branch/main/src/wiki-reference/README.md
