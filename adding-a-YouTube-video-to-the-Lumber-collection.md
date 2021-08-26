### adding a YouTube video to the Lumber collection

* [add video to YouTube](https://github.com/uidaholib/spec-lumber/wiki/adding-a-YouTube-video-to-the-Lumber-collection#step-1-add-video-to-youtube)
* [add metadata to csv sheet](https://github.com/uidaholib/spec-lumber/wiki/adding-a-YouTube-video-to-the-Lumber-collection#step-2-add-metadata-to-csv-sheet)
* [add csv sheet to GitHub repository](https://github.com/uidaholib/spec-lumber/wiki/adding-a-YouTube-video-to-the-Lumber-collection#step-3-add-csv-sheet-to-github-repository)
* [preview your changes](https://github.com/uidaholib/spec-lumber/wiki/adding-a-YouTube-video-to-the-Lumber-collection#step-4-preview-your-changes)
* push changes (this is a 3-step process)
     * [stage](https://github.com/uidaholib/spec-lumber/wiki/adding-a-YouTube-video-to-the-Lumber-collection#step-5-stage-your-changes)
     * [commit](https://github.com/uidaholib/spec-lumber/wiki/adding-a-YouTube-video-to-the-Lumber-collection#step-6-commit-your-changes)
     * [push](https://github.com/uidaholib/spec-lumber/wiki/adding-a-YouTube-video-to-the-Lumber-collection#step-7-push-your-changes)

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

### Step 3: add csv sheet to GitHub repository
1. open the [Lumber metadata csv](https://docs.google.com/spreadsheets/d/1xWchO9307LPl_M6xZy00ttSFlqHV5UXS27k8EnrCOC0/edit?usp=sharing) Google sheet and go to `File/Download/comma-separated values (.csv)` to download the Google sheet as a csv
2. open Windows File Explorer and navigate to `Documents/GitHub/spec-lumber/_data` and replace the existing `lumber.csv` with the csv you just downloaded from Google sheets

### Step 4: preview your changes
1. when you've finished adding your YouTube video metadata to the Lumber metadata csv, you can preview the post by typing `bundle exec jekyll s -i` into the terminal
2. search for your video

### Step 5: stage your changes
1. Go to the Source Control view in Visual Studio Code

![](https://harvester.lib.uidaho.edu/assets/img/image4.png)

2. click on the "+" (plus) symbol to stage your changes

![](https://harvester.lib.uidaho.edu/assets/img/image12.png)

### Step 6: commit your changes
1. once your changes are staged, add a descriptive message about what your changes are. Then click on the "checkmark" to commit your changes to your local GitHub repository on your local machine

### Step 7: push your changes
1. open GitHub Desktop. You should see your descriptive message on the bottom left. If you've committed changes by accident, you can undo your commit here. If you want to push your commit, click on "Push Origin" at the top. This will push your commits to the cloud GitHub Repo, and will make your changes live on the Harvester website in approx. 5-10 minutes.

![](https://harvester.lib.uidaho.edu/assets/img/image2.png)