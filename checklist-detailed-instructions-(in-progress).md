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

![](https://harvester.lib.uidaho.edu/assets/img/image1.png)

### Step 2: add images
1. open Windows File Explorer
2. add images to `Documents/GitHub/spec-lumber/objects/archives folder`

### Step 3: add metadata
1. add image metadata to the [Lumber metadata csv](https://docs.google.com/spreadsheets/d/1xWchO9307LPl_M6xZy00ttSFlqHV5UXS27k8EnrCOC0/edit?usp=sharing) Google sheet
     * NOTE: if your images are .tiff or anything other than .jpg, you **must** add the filename extension as .jpg in the metadata sheet because jpgs will be generated when you run the rake generate_derivatives command. This can lead to broken images in the jekyll preview and live Harvester post.