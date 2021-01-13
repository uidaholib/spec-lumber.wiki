We would prefer that you generally use the include commands for images and pdfs, which are: 

- `{% include feature/image.html ...%}` -- these are for images in the lumber collection or external
- {% include feature/digital-image.html ...%} -- these are for images from our digital collections that are generated via the JSON files in the _data/digcoll/ directory
- `{% include feature/digital-pdf-image.html ...%}` -- these are for images from CONTENTdm of the first page of a pdf. Sometimes, this does not work, depending on the collection. 
- `{% include feature/digital-pdf-embed.html ...%}` -- this embeds the pdf from a digital collection. THIS WORKS!
- `{% include feature/item-pdf-embed.html ...%}` -- this is for embedding pdfs from the lumber collection

** Let's not embed images or the documents from external pdfs-- I just don't think that's necessary. **

However, particularly with PDFs, there are some use cases where including the image of the pdf from CONTENTdm might be best accomplished by including a 'singleitem' link. 

## When to use singleitem links

for some pdfs, using the singleitem link for the embed is the best solution, as CONTENTdm sometimes changes the number of the image used to represent the item rather than it's contentdm-id number. 

Example: `{% include feature/image.html objectid="https://digital.lib.uidaho.edu/digital/api/singleitem/image/ui_ep/645/default.jpg" link="https://www.lib.uidaho.edu/digital/uiext/items/uiext665.html" capition="Analysis of potato packing costs in Idaho, 1950 - 1951 seasons (208, Experiment Station Bulletin, 1954)" %}`

## when not to use them

Whenever you are including an image from a photo collection. These photos should be represented like so: 

- `https://digital.lib.uidaho.edu/digital/iiif/cccidaho/177/full/pct:40/0/default.jpg`
`
you can change the number after "pct:" to make the image larger or smaller depending on your needs. 

