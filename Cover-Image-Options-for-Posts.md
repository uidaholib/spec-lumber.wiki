The cover image for posts determine the image that your post will be linked with in the browse page, the post listing pages (like the home page), and on the post's top itself. There are three options for including images here. 

## Including an image from the lumber blog collection

Simply add the object id of the image you'd like to include in the `cover-image` variable` 

*EXAMPLE* 
  - add `lumber023` to the `cover-image` variable in the frontmatter of your post.

## Including an external image as your cover image

Simply add the image link in the `cover-image` variable. 

*EXAMPLE* 
  - If you wanted to include a picture of this handsome gentleman, you'd add `https://imagesvc.meredithcorp.io/v3/mm/image?q=85&c=sc&poi=face&w=1482&h=988&url=https%3A%2F%2Fstatic.onecms.io%2Fwp-content%2Fuploads%2Fsites%2F6%2F2015%2F07%2Fjoe-dirt-2.jpg` to your `cover-image` variable


## Including a UI Digital Collection Image as a cover image

You can use any image from our digital collections as the cover image for your blog poast. You do so via the frontmatter in your blog post. 

1. Add the objectid for the image you're using. This is the final portion of an items web url, minus the extension. 
2. Add the collection's url path in a `cover-image-collection` variable

*EXAMPLE* 

If you wanted to include [this image](https://www.lib.uidaho.edu/digital/archivalidaho/items/archivalidaho904.html), you would:
- enter `archivalidaho904` in the `cover-image variable` 
- enter `archivalidaho` in the `cover-image-collection` variable. 

***IMPORTANT NOTE:*** Sometimes the url path for a collection is slightly different than its CONTENTdm collection url path. If that is the case, you'll need to add one more variable -- follow step 3 below. 

3. Add the collection's CONTENTdm path in a `cover-image-cdm-collection` variable

*EXAMPLE* 

If you were including [this item](https://www.lib.uidaho.edu/digital/crbp/items/crbp1327.html) you would
- enter `crbproj` in the `cover-image-cdm-collection` variable
- enter `crbp` in the `cover-image-collection` variable. 
- enter `crbp1327` in the `cover-image` variable
 

### Collections where collection and cdm-collection diverge:

*(if you run into others, please add them here!)*

- [Army Corps of Engineers and PNW Dam Construction Photographs](https://www.lib.uidaho.edu/digital/crbp/) 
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
---
```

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
---
```

## Using a jpg derived from a pdf

A pdf added to the lumber.csv cannot be used as the cover image for the blog post, so you will have to use a jpg. To do this, you will use the link to the jpg that was generated when you performed "rake generate_derivatives" and added to the Webpages>Library>spec>harvester>objects folder. The link you will use has two parts. 

The first part is: https://webpages.uidaho.edu/library/spec/harvester/objects/

The second part is the file's name.

For example, the link for [this image](https://webpages.uidaho.edu/library/spec/harvester/objects/mg387_03.jpg) is: 

*https://webpages.uidaho.edu/library/spec/harvester/objects/mg387_03.jpg*

Full example, with a `jpg link`

```
---
title: Minidoka Letter
date: 2021-02-19 11:47:45 -0800
tags: [Minidoka; concentration camps; World War II; Japanese immigrants; Japanese Americans; letters]
subtitle: Digital Memories
cover-image: https://webpages.uidaho.edu/library/spec/harvester/objects/mg387_03.jpg
categories: [Digital Memories]
---
```