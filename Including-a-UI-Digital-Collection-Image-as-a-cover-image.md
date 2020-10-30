You can use any image from our digital collections as the cover image for your blog poast. You do so via the frontmatter in your blog post. 

1. Add the objectid for the image you're using. This is the final portion of an items web url, minus the extension. 
  - *EXAMPLE* If you wanted to include [this image](https://www.lib.uidaho.edu/digital/archivalidaho/items/archivalidaho904.html), you would enter `archivalidaho904` in the cover-image variable. 
2. Add the collection's url path in a `cover-image-collection` variable
  - *EXAMPLE* To keep with our example from above, you would enter `archivalidaho` in the `cover-image-collection` variable. 

***IMPORTANT NOTE:*** Sometimes the url path for a collection is slightly different than its CONTENTdm collection url path. If that is the case, you'll need to add one more variable -- follow step 3 below. 

3. Add the collection's CONTENTdm path in a `cover-image-cdm-collection` variable
  - *EXAMPLE* If you were including [this item](https://www.lib.uidaho.edu/digital/crbp/items/crbp1327.html) you would enter from  `crbproj` in the `cover-image-cdm-collection` variable and `crbp` in the cover-image-collection variable. 
 

### Collections where collection and cdm-collection diverge:

*(if you run into others, please add them here!)*

- Columbia River Basin Project 
  - *Collection* = `crbp` | *CONTENTdm Collection* == `crbproj`

Full example, with a `cover-image-collection`
```
---
title: Cattle guards 
date: 2020-04-16
tags: ["cattle","guards","ccc"]
subtitle: 
cover-image-collection: archivalidaho
cover-image: archivalidaho904
---```


Full example, with a `cover-image-cdm-collection`
```
---
title: Oh Dam! it's John Day Lock and Dam
date: 2020-03-16
tags: ["ohdam","ohdam!","dam","dams","hydraulic","electricity","water","irrigation","ColumbiaRiver","ColumbiaRiverBasin"]
subtitle: 
cover-image-cdm-collection: crbproj
cover-image-collection: crbp
cover-image: crbp1234
categories: ["Oh Dam!"]
---```