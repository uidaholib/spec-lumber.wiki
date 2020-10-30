You can use any image from our digital collections as the cover image for your blog poast. You do so via the frontmatter in your blog post. 

1. Add the objectid for the image you're using. This is the final portion of an items web url, minus the extension. 
  - *EXAMPLE* If you wanted to include the image at `https://www.lib.uidaho.edu/digital/archivalidaho/items/archivalidaho904.html`, you would enter `archivalidaho904` in the cover-image variable. 
2. Add the collection's url path in a `cover-image-collection` variable
  - *EXAMPLE* To keep with our example from above, you would enter `archivalidaho` in the `cover-image-collection` variable. 

Full example, with a `cover-image-cdm-collection`
``` ---
title: Oh Dam! it's John Day Lock and Dam
date: 2020-03-16
tags: ["ohdam","ohdam!","dam","dams","hydraulic","electricity","water","irrigation","ColumbiaRiver","ColumbiaRiverBasin"]
subtitle: 
cover-image-cdm-collection: crbproj
cover-image-collection: crbp
cover-image: crbp1234
categories: ["Oh Dam!"]
---```