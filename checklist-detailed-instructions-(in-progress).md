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

     * NOTE: if your terminal does NOT look like this, try the following:
          * make sure you're viewing the "Terminal tab" (view tabs at top left of screenshot)
          * make sure your terminal is using Bash. You can view different terminal types where it says "1: bash" in the screenshot and use the drop down menu to select the correct terminal

### Step 7: generate derivatives
1. in Visual Studio Code, type `rake generate_derivatives` into the terminal and hit Enter. This should create derivatives of the digital object(s) you put into the `Documents/GitHub/spec-lumber/objects/archives` folder.

### Step 8: add derivatives to the S: Drive
1. move derivatives FROM `Documents/GitHub/spec-lumber/objects` TO `Shared (S:) drive/Webpages/Library/spec/harvester/objects`
     * NOTE: it's important to move derivatives into the correct folder, or it can lead to broken images. Use the color code: 

![](https://harvester.lib.uidaho.edu/assets/img/image5.png)

### Step 9: create new markdown file
1. in Visual Studio Code, type `rake new_post title="title of post"` into the terminal and hit the Enter key. A new post should be created in the `_posts` folder (which you can find in the left-hand navigation menu in Visual Studio Code)

![](https://harvester.lib.uidaho.edu/assets/img/image3.png)