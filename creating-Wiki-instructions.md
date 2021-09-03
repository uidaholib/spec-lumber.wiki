### checklist for creating Wiki instructions

* [navigate to the GitHub Repository](https://github.com/uidaholib/spec-lumber/wiki/creating-Wiki-instructions#step-1-navigate-to-the-github-repository)
* [create a new Wiki page](https://github.com/uidaholib/spec-lumber/wiki/creating-Wiki-instructions#step-2-create-a-new-wiki-page)
* [add screenshots to the repository](https://github.com/uidaholib/spec-lumber/wiki/creating-Wiki-instructions#step-3-add-screenshots-to-the-repository)
* [include screenshots in the Wiki](https://github.com/uidaholib/spec-lumber/wiki/creating-Wiki-instructions#step-4-include-screenshots-in-the-wiki)


***

### Step 1: navigate to the GitHub Repository
1. login to [GitHub](https://github.com/)
2. navigate to the [spec-lumber repository](https://github.com/uidaholib/spec-lumber)
     * NOTE: the repository path is https://github.com/uidaholib/spec-lumber

3. navigate to the Wiki within the spec-lumber repository
     * NOTE: you should see the "edit" and "New Page" button towards the top right of the screen if you have editing access to the repository. If you don't have editing access, you'll need to contact DDS to add you to the repository.

![](https://harvester.lib.uidaho.edu/assets/img/wiki1.JPG)

### Step 2: create a new Wiki page
1. click on the "New Page" button at the top right of the screen

![](https://harvester.lib.uidaho.edu/assets/img/wiki2.JPG)

It will take you to a new screen to create a new page in an editor. This editor uses Markdown language. See this [Basic Syntax](https://www.markdownguide.org/basic-syntax/) guide for a refresher.
     * NOTE: a hack to format new instructions the same way as old instruction is to navigate to another page that's already written and hit "Edit" to see the Markdown syntax used to create that page. However, you must be cautious to not accidentally edit that page while it's open...

![](https://harvester.lib.uidaho.edu/assets/img/wiki3.JPG)

### Step 3: add screenshots to the repository
To add screenshots to Wiki instructions, you'll need GitHub Desktop and Visual Studio Code. Please note that adding screenshots to the "Assets" folder means you can link to them but they will not show up on the Harvester as a digital object!

1. fetch origin from spec-lumber repository in GitHub Desktop
     * Open GitHub Desktop
     * Set "Current Repository" to "spec-lumber"
     * click "fetch origin"

![](https://harvester.lib.uidaho.edu/assets/img/image14.png)

2. open Visual Studio Code
     * open GitHub Desktop and click "Open in Visual Studio Code." This will open the spec-lumber repository in Visual Studio Code

![](https://harvester.lib.uidaho.edu/assets/img/image7.png)

3. open Windows File Explorer and navigate to `Documents/GitHub/spec-lumber/assets/img`. This is where you'll add all your screenshots!
     * NOTE: remember that since this folder is a local copy of the GitHub repository, you'll need to stage, commit, and push your changes (which is adding new digital objects) at the end

![](https://harvester.lib.uidaho.edu/assets/img/wiki4.JPG)

### Step 4: include screenshots in the Wiki

1. The include command in the Wiki editor is: `![](https://harvester.lib.uidaho.edu/assets/img/image.jpg)` 
     * NOTE: the "image.jpg" at the end of the include is just the file and extension of whatever file you're pointing to. 
     * NOTE: the extension is case-sensitive. If your file is .JPG and you write .jpg in the include command, it won't work. 