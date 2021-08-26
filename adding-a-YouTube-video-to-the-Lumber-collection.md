### adding a YouTube video to the Lumber collection

* [add video to YouTube](https://github.com/uidaholib/spec-lumber/wiki/adding-a-YouTube-video-to-the-Lumber-collection#step-1-add-video-to-youtube)
* [add metadata to csv sheet](https://github.com/uidaholib/spec-lumber/wiki/adding-a-YouTube-video-to-the-Lumber-collection#step-2-add-metadata-to-csv-sheet)
* push changes (this is a 3-step process)
     * [stage]()
     * [commit]()
     * [push]()

***

### Step 1: add video to YouTube
1. login to your YouTube account
2. find where you can upload a video

![](https://harvester.lib.uidaho.edu/assets/img/youtubecreate1.JPG)

3. upload the video

### Step 2: add metadata to csv sheet
1. add metadata to the [Lumber metadata csv](https://docs.google.com/spreadsheets/d/1xWchO9307LPl_M6xZy00ttSFlqHV5UXS27k8EnrCOC0/edit?usp=sharing) Google sheet
     * NOTE: leave the "filename" field blank because you're not actually adding the raw video file to the collection, you're just linking to the YouTube video
     * NOTE: "type" should be `Image;MovingImage`
     * NOTE: "format" should be `video/mp4`
     * NOTE: in the "youtubeid" field, add the YouTube identification number, NOT the full URL. To find this, go to the YouTube page, look at the URL address, and look for the string of numbers and letters at the end:

![](https://harvester.lib.uidaho.edu/assets/img/youtubeid.JPG)

![](https://harvester.lib.uidaho.edu/assets/img/youtubeidcsv.JPG)

### Step 3: preview your changes
1. when you've finished adding your YouTube video metadata to the Lumber metadata csv, you can preview the post by typing `bundle exec jekyll s -i` into the terminal
### Step 4: 