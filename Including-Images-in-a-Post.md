There are a couple of ways to include images in your blog posts by using an `include` command. 

## Using *include feature/image.html* 

To include an image from the lumber blog collection, use this command: 

> {% include feature/image.html objectid="{THE_OBJECTID_OF_THE_IMAGE_YOU_WANT}" %}

To include an image from an external source, you'd use the same command, but paste the image link in the `objectid` variable and add a caption to your item by adding a `caption` variable:

> {% include feature/image.html objectid="{THE_IMAGE_LINK_OF_THE_IMAGE_YOU_WANT}" link="{THE_LINK_TO_THE_PAGE_WITH_THE_IMAGE_YOU_WANT}"  caption="{YOUR_CAPTION_DESCRIBING_THE_IMAGE}" %}

Other options for this include command include:

    - "width" will use Bootstrap sizing to set the % size, choose from "25", "50", "75", or "100"
    - "float" will use Bootstrap float utility to add float, choose from "left" or "right"
    - "caption" by default the figure include automatically adds the title of the item from your metadata.  
    - "link"  will create the link that a user will follow if they click on the image
    - "target_blank" if you enter anything in this variable, the link will go to a new page

***Including multiple images***

To include multiple images, add additional objectids to the `objectid` variable and separate them with a semi-colon. 

*Example*

> {% include feature/image.html objectid="lumber023;lumber024;lumber030" %}

This will separate each image into an evenly spaced figure in one row on the page. 


## Including images from Digital Collections by using *include feature/digital-image.html* 

This command functions basically the same as the above command, except in order for it to pull images from our data, you'll need to include additional variables. 

To add an image from a digital collection, add the `objectid` and the `collection` it's coming from, like so: 

> {% include feature/digital-image.html objectid="dworshak1131" collection="dworshak" %} 

To add multiple images, just add more objectids, as detailed above, separated by semi-colons. 

*Note that you must only use images from the same collection if you're including muliple images from an external digital collection.* 

***IMPORTANT NOTE:*** Sometimes the url path for a collection is slightly different than its CONTENTdm collection url path. If that is the case, you'll need to add one more variable -- like so: 

> {% include feature/digital-image.html objectid="crbp1234" cdm-collection="crbproj" collection="crbp" %}

> {% include feature/digital-image.html objectid="nwpostcards640" collection="postcards"  cdm-collection="nwpostcards" %}
 
#### Coomon Collections with issues like the above

1. Barnard Stockbridge Collection: 
     * collection="barstock"
     * cdm-collection="bar-stock"
2. Columbia River Basin Project: Dam Construction in the Pacific Northwest
     * collection="crbp"
     * cdm-collection="crbproj"
3. Northwest Postcards: 
     * collection="postcards"
     * cdm-collection="nwpostcards"
4. Kyle Laughlin Photographs:
     * collection="laughlin"
     * cdm-collection="spec_kl"
5. UI Campus Photograph Collection
     * collection="campus"
     * cdm-collection="pg1"
6. University of Idaho Historical Photos
     * collection="uihistorical"
     * cdm-collection="spec_uihp"

## all collections with differences

- List of all of them [Digital collections and Paths Spreadsheet](https://docs.google.com/spreadsheets/d/1KkGi3G6CTU5q9td3S9zW8B5geaxLw1LtmMD0MIXv8oA/edit?usp=sharing)


### Some possible issues

This command is iterating over JSON files that can be found in the **_data/digcoll/** folder. This data may not be totally current, or it may not be set up to serve your needs. It's possible the collection itself may need updating (check the branch and see when it was last updated, and if it needs it, go ahead and merge the master and then let Olivia know). 

It's also possible that the data included isn't up to date with the data from the collection. In which case, you'd just need to download the json file for the collection from [our data lake page](https://www.lib.uidaho.edu/digital/data/), rename it with the url path of the collection, and update the repository.

This command is also based on collections that have items in CONTENTdm. If you're trying to include items from a stand alone collection, like 1918flu, you'll need to treat the item like an external link, using both the 'caption' and 'link' variables to make it accessible and grabbing the image link from the image on the item page. 





