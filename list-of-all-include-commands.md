### list of all `include` commands

- [image.html](https://github.com/uidaholib/spec-lumber/wiki/list-of-all-include-commands#imagehtml)
- [digital-image.html](https://github.com/uidaholib/spec-lumber/wiki/list-of-all-include-commands#digital-imagehtml-includes)
- [item-pdf-embed.html](https://github.com/uidaholib/spec-lumber/wiki/list-of-all-include-commands#item-pdf-embedhtml-includes)

---

### image.html
- `{% include feature/image.html objectid="lumber###' %}`
     - use this for images that are added to the Lumber collection (grab the objectid from the [lumber spreadsheet](https://docs.google.com/spreadsheets/d/1xWchO9307LPl_M6xZy00ttSFlqHV5UXS27k8EnrCOC0/edit?usp=sharing))
- `{% include feature/image.html objectid="link to object' link="link to page" caption="whatever the caption is" %}`
     - use this for images that are NOT in the Lumber collection

### digital-image.html includes
For specific instructions on each collection, see the [digital collections and paths FOR HARVESTER](https://docs.google.com/spreadsheets/d/1y0PPpEhYQp5Uxc9ssgKglKJUxbsbDQryyzNx8HHjCac/edit?usp=sharing) spreadsheet. The third include command listed here will work for collections that you can't figure out - it's a fail-safe!
- `{% include feature/digital-image.html collection="path" objectid="objectid" %}`
- `{% include feature/digital-image.html cdm-collection="cdmid" collection="path" objectid="objectid" %}`
- `{% include feature/image.html objectid="link to object' link="link to page" caption="whatever the caption is" %}`

### item-pdf-embed.html includes
- `{% include feature/item-pdf-embed.html objectid="lumber###" %}`