This is a selection of the relevant includes for Harvester, followed by a brief explanation of when/how to use them: 

## Images

`{% include feature/image.html objectid="lumber###" %}`

-Use this include when you want to include an image you have recorded in the lumber spreadsheet and added to the objects server. 

`{% include feature/digital-image.html cdm-collection="cdmid" collection="path" objectid="objectid" %}`

-Use this include for digital collections items that were created in the ContentDM era.

`{% include feature/image.html objectid="link to object" link="link to page" caption="caption" %}`

-Use this include for any digital collections item. 


## PDFs

`{% include feature/item-pdf-embed.html objectid="lumber###" %}`

-This embeds an entire PDF that users can scroll through. Supports only one item per line; if you want to include multiple embedded PDFs, use this entire include multiple times. 

`{% include feature/item-pdf-image.html objectid="lumber###" %}`

-This embeds just a static thumbnail/preview of one page of the PDF. Can support multiple objects, separated by ;


## A/V

`{% include feature/audio.html objectid="demo_003" %}`

-For audio items recorded in the lumber spreadsheet and added to the objects server. 

`{% include feature/item-video-embed.html objectid="demo_003" %}`

-For video items recorded in the lumber spreadsheet and added to the objects server. 

