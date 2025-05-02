### checklist for a blog post with objects added to the Lumber collection
* [fetch origin from spec-lumber repository in GitHub Desktop](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-1-fetch-origin-from-spec-lumber-repository-in-github-desktop)
* [add digital objects to GitHub repository](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-2-add-digital-objects-to-github-repository)
* [add metadata to csv sheet](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-3-add-metadata-to-csv-sheet)
* [add csv sheet to GitHub repository](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-4-add-csv-sheet-to-github-repository)
* [generate derivatives of digital objects](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-7-generate-derivatives-of-digital-objects)
* [move derivatives to S: Drive](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-8-move-derivatives-to-s-drive)
* [create new markdown file in Visual Studio Code](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-9-create-new-markdown-file-in-visual-studio-code)
* [add frontmatter to post](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-10-add-frontmatter-to-post)
* [add digital objects to post](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-11-add-digital-objects-to-post)
* [preview your post](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-13-preview-your-post)
* push changes (this is a 3-step process)
     * [stage](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-14-stage-your-changes)
     * [commit](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-15-commit-your-changes)
     * [push](https://github.com/uidaholib/spec-lumber/wiki/checklist-for-a-blog-post-with-objects-added-to-the-Lumber-collection#step-16-push-your-changes)

***

### Step 1: fetch origin from spec-lumber repository in GitHub Desktop
1. Open GitHub Desktop
2. Set "Current Repository" to "spec-lumber"
3. click "fetch origin"

![](https://harvester.lib.uidaho.edu/assets/img/image14.png)

### Step 2: add digital objects to GitHub repository
1. open Windows File Explorer
2. add images to `Documents/GitHub/spec-lumber/objects/archives` folder

### Step 3: add metadata to csv sheet
1. add image metadata to the [Lumber metadata csv](https://docs.google.com/spreadsheets/d/1xWchO9307LPl_M6xZy00ttSFlqHV5UXS27k8EnrCOC0/edit?usp=sharing) Google sheet
     * NOTE: view this [metadata guide](https://github.com/uidaholib/spec-lumber/wiki/metadata-sheet) if you're unsure how to fill out spreadsheet
     * NOTE: if your images are .tiff or anything other than .jpg, you **must** add the filename extension as .jpg in the metadata sheet because jpgs will be generated when you run the `rake generate_derivatives` command. Failing to do this can lead to broken images in the jekyll preview and live Harvester.
     * NOTE: file names cannot contain any spaces, or the `rake generate_derivatives` command will not work.
     * NOTE: file naming best practice includes only using lowercase letters, and using descriptive naming (i.e. `pg83-folder2-item5`).

### Step 4: add csv sheet to GitHub repository
1. open the [Lumber metadata csv](https://docs.google.com/spreadsheets/d/1xWchO9307LPl_M6xZy00ttSFlqHV5UXS27k8EnrCOC0/edit?usp=sharing) Google sheet and go to `File/Download/comma-separated values (.csv)` to download the Google sheet as a csv
2. open Windows File Explorer and navigate to `Documents/GitHub/spec-lumber/_data` and replace the existing `lumber.csv` with the csv you just downloaded from Google sheets

### Step 5: open Visual Studio Code
1. open GitHub Desktop and click "Open in Visual Studio Code." This will open the spec-lumber repository in Visual Studio Code

![](https://harvester.lib.uidaho.edu/assets/img/image7.png)

### Step 6: open terminal
1. in Visual Studio Code, click on "Terminal" and "New Terminal" in the top menu
     * NOTE: make sure the terminal is set to "bash." The terminal should look similar to this: 

![](https://harvester.lib.uidaho.edu/assets/img/image1.png)

If your terminal does NOT look like this, try the following:
* make sure you're viewing the "Terminal tab" (view tabs at top left of screenshot)
* make sure your terminal is using Bash. You can view different terminal types where it says "1: bash" in the screenshot and use the drop down menu to select the correct terminal.

### Step 7: generate derivatives of digital objects
1. in Visual Studio Code, type `rake generate_derivatives` into the terminal and hit Enter. This should create derivatives of the digital object(s) you put into the `Documents/GitHub/spec-lumber/objects/archives` folder.

### Step 8: move derivatives to objects server
1. move derivatives FROM `Documents/GitHub/spec-lumber/objects` TO the objects server, folder "harvester".
     * NOTE: as of April 2025, objects server replaced 'Shared (S:) drive/Webpages/Library/spec/harvester/objects' as the destination for Harvester images.
     * NOTE: it's important to move derivatives into the correct folder, or it can lead to broken images. Move small into small, thumbs into thumbs, and so on. Use the color code: 

![](https://harvester.lib.uidaho.edu/assets/img/image5.png)

2. if you do not have access to the objects server, send your images and derivatives to the Digital Archivist or another employee with access. Ensure that the items have been received and moved to the server before deleting them from your GitHub folder. 

### Step 9: move archival scans to the archive drive 
1. move your high-quality scans for each image to: digital-collections/Collections/Special Collections Harvester/archives

### Step 10: create new markdown file in Visual Studio Code
1. in Visual Studio Code, type `rake new_post title="title of post"` into the terminal and hit the Enter key. A new post should be created in the `_posts` folder (which you can find in the left-hand navigation menu in Visual Studio Code)
     * NOTE: the "date" field at the top of the blog post is what dictates when the post goes live on Harvester. The file name (left hand menu) includes the date, but has no effect on when the post goes live. BEST PRACTICE is to match these two dates to whenever you want the post to go live. To change the file name, right-click on the file name (left hand menu) and click "Rename."

![](https://harvester.lib.uidaho.edu/assets/img/image3.png)

### Step 11: add frontmatter to post
1. in Visual Studio Code, open the new post you just created. Add the top fields as applicable.
     * NOTE: check out [Cover Images Options for Posts](https://github.com/uidaholib/spec-lumber/wiki/Cover-Image-Options-for-Posts) for more options
     * NOTE: check out [Creating a Series and Adding a Post to a Series](https://github.com/uidaholib/spec-lumber/wiki/Creating-a-Series-and-Adding-a-Post-to-a-Series) if your post is part of a series
     * NOTE: tags and categories must be formatted as follows, or it will break:

![](https://harvester.lib.uidaho.edu/assets/img/image13.png)

### Step 12: add digital objects to post
1. to add images to the body of the post, use the following command and add the objectid from the Lumber csv spreadsheet:
     `{% include feature/image.html objectid="lumber###" %}`

     * NOTE: check out [Including Images in a Post](https://github.com/uidaholib/spec-lumber/wiki/Including-Images-in-a-Post) for all image include options

### Step 13 (optional): include images side-by-side
1. to include images side-by-side, you can format the include command like this: 
`{% include feature/image.html objectid="lumber###;lumber###;lumber###" %}`

### Step 14: preview your post
1. when the content of your post has been written in Visual Studio Code and the images and derivatives have been moved to the objects server, you can preview the post by typing `rake dev` into the terminal. Hold down command and click on the server address (e.g., http://127.0.0.1:4000) to open the site preview.
     * NOTE: the date field at the top must be set for the present day or before. If the date is set for the future, you won't be able to view the post in the preview.

![](https://raw.githubusercontent.com/uidaholib/spec-lumber/a954276d61764765fb1597ba178c9466ba524c09/assets/img/rake-dev.png)

NOTE: if you receive a terminal error like this, it means there is an error in the code that is preventing it from fully parsing. The error will tell you which file, line, and column to look in, so you can narrow your search for the error. Here is the terminal error it will show you:

![](https://harvester.lib.uidaho.edu/assets/img/image6.png)

Here is the error (should be `["category"]` with a closing bracket.

![](https://harvester.lib.uidaho.edu/assets/img/image10.png)

### Step 15: stage your changes
1. Go to the Source Control view in Visual Studio Code

![](https://harvester.lib.uidaho.edu/assets/img/image4.png)

2. click on the "+" (plus) symbol to stage your changes

![](https://harvester.lib.uidaho.edu/assets/img/image12.png)

### Step 16: commit your changes
1. once your changes are staged, add a descriptive message about what your changes are. Then click on the "checkmark" to commit your changes to your local GitHub repository on your local machine

![](https://harvester.lib.uidaho.edu/assets/img/image11.png)

### Step 17: push your changes
1. open GitHub Desktop. You should see your descriptive message on the bottom left. If you've committed changes by accident, you can undo your commit here. If you want to push your commit, click on "Push Origin" at the top. This will push your commits to the cloud GitHub Repo, and will make your changes live on the Harvester website in approx. 5-10 minutes, or whenever the post is scheduled. 

![](https://harvester.lib.uidaho.edu/assets/img/image2.png)