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
- `intro-reference-targets.json` records canonical reference targets and QR link
  mappings for the introductory books.

The [micro:bit LED address illustration](illustrations/microbit-v2-led-addresses.svg)
adds labels to the front view of the [original board drawing][board-art].
Edit the SVG's `electrical-addresses` group to move or change the labels.
Export the wiki image with
`rsvg-convert -w 1200 illustrations/microbit-v2-led-addresses.svg -o Microbit_V2_LED_addresses.png`
from this directory.

[board-art]: https://git.baldvin.net/educationmatters/compy/src/commit/25806bd0a7355bd59bf671179c68988a222036cb/lesson-plans/neokids-week/img/microbit-big.svg

Edit the wikitext directly. Keep explanations, examples, images, tables, and
source credits as authored content. Structured API templates provide the
separate contract information.

Synchronization preserves the authored wiki source and checks the saved
content after each update. If an article or upload you plan to publish has
changed on the wiki, import the new version and reconcile the differences first.
The [synchronization guide][sync] documents the workflow, including uploading
new guide screenshots.

`Compy Guide` pages (`Compy Guide`, `Compy Guide/*`) are the single authored
source for the user guide. `Template:Compy Guide facts` holds generated build
and bundled-program facts separately from authored prose. After editing guide
prose or tracked screenshots, regenerate the offline Markdown chapters and
`Compy-Guide.pdf` following the [guide export workflow][guide].

The [reference and introductory books][book] are generated from a wiki capture.
`Module index` sets the reference chapter hierarchy, `Introductions` sets the
introductory book order alongside `intro-reference-targets.json`, and
`Compy Docs:Reference build profile` records book scope, including
`Separate books` for Compy Guide pages.

[sync]: https://git.baldvin.net/educationmatters/compy-project/src/branch/main/src/wiki-sync/README.md
[book]: https://git.baldvin.net/educationmatters/compy-project/src/branch/main/src/wiki-reference/README.md
[guide]: https://git.baldvin.net/educationmatters/compy-project/src/branch/main/src/doc-generator/README.md
