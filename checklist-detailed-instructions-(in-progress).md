### Harvester checklist
* fetch origin from spec-lumber repository in GitHub Desktop
* add digital objects to GitHub repository
* add metadata to csv sheet
* add csv sheet to GitHub repository
* generate derivatives of digital objects
* more derivatives to S: Drive
* create new markdown file in Visual Studio Code
* use correct "include" command for your digital object(s)
* push changes
     * stage
     * commit
     * push

***

### Step 1: fetch origin
1. Open GitHub Desktop
2. Set "Current Repository" to "spec-lumber"
3. click "fetch origin"

![](https://harvester.lib.uidaho.edu/assets/img/image14.png)

### Step 2: add images
1. open Windows File Explorer
2. add images to `Documents/GitHub/spec-lumber/objects/archives folder`

### Step 3: add metadata
1. add image metadata to the [Lumber metadata csv](https://docs.google.com/spreadsheets/d/1xWchO9307LPl_M6xZy00ttSFlqHV5UXS27k8EnrCOC0/edit?usp=sharing) Google sheet
     * NOTE: if your images are .tiff or anything other than .jpg, you **must** add the filename extension as .jpg in the metadata sheet because jpgs will be generated when you run the `rake generate_derivatives` command. This can lead to broken images in the jekyll preview and live Harvester post.
     * NOTE: file names cannot contain any spaces, or the `rake generate_derivatives` command will not work.
     * NOTE: file naming best practice includes only using lowercase letters, and using descriptive naming (i.e. `pg83-folder2-item5`).

### Step 4: add the csv sheet to the GitHub repo
1. open the [Lumber metadata csv](https://docs.google.com/spreadsheets/d/1xWchO9307LPl_M6xZy00ttSFlqHV5UXS27k8EnrCOC0/edit?usp=sharing) Google sheet and go to `File/Download/comma-separated values (.csv)` to download the Google sheet as a csv
2. open Windows File Explorer and navigate to `Documents/GitHub/spec-lumber/_data` and replace the existing `lumber.csv` with the csv you just downloaded from Google sheets

### Step 5: open Visual Studio Code
1. open GitHub Desktop and click "Open in Visual Studio Code." This will open the spec-lumber repository in Visual Studio Code

![](https://harvester.lib.uidaho.edu/assets/img/image7.png)

### Step 6: open terminal
1. in Visual Studio Code, click on "Terminal" and "New Terminal" in the top menu
     * NOTE: make sure the terminal is set to "bash." The terminal should look similar to this: 

![](https://harvester.lib.uidaho.edu/assets/img/image1.png)