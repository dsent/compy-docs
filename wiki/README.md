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

Synchronization preserves the authored wiki source and checks the saved
content after each update. If an article or upload you plan to publish has
changed on the wiki, import the new version and reconcile the differences
first. The [synchronization guide][sync] documents the workflow.

The [reference books][book] are generated from a wiki capture. `Module index`
sets their chapter hierarchy, and `Compy Docs:Reference build profile`
records their scope.

[sync]: https://git.baldvin.net/educationmatters/compy-project/src/branch/main/src/wiki-sync/README.md
[book]: https://git.baldvin.net/educationmatters/compy-project/src/branch/main/src/wiki-reference/README.md
