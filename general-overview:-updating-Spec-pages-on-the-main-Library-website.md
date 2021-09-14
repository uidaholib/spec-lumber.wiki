### Important Note
This set of instructions is slightly different than other instructions. Since there are an infinite number of ways to edit the Spec website, these instructions offer a general guideline on how to begin editing. These pertain to the following examples of edits:
- updating department hours or contact info
- replacing images or videos
- updating department policies

---

### checklist and a general overview of updating Spec pages on the main Library website

- [fetch origin from the main-web-redesign_draft repostiroy in GitHub Desktop](https://github.com/uidaholib/spec-lumber/wiki/general-overview:-updating-Spec-pages-on-the-main-Library-website#step-1-fetch-origin-from-the-main-web-redesign_draft-repository-in-github-desktop)
- [open Visual Studio Code](https://github.com/uidaholib/spec-lumber/wiki/general-overview:-updating-Spec-pages-on-the-main-Library-website#step-2-open-visual-studio-code)
- navigate to the Special Collections sections of files
     - `content/special-collections`
     - `data` (csv files that begin with `spec_` such as `spec_accession_list.csv` or `spec_searchtools.csv`)
- update existing pages or create new pages

---

### Step 1: fetch origin from the main-web-redesign_draft repository in GitHub Desktop
1. open GitHub Desktop
2. set "Current Repository" to "main-web-redesign_draft"
3. set "Current Branch" to "main"
5. click "fetch origin"

![](https://harvester.lib.uidaho.edu/assets/img/mainweb1.JPG)

### Step 2: open Visual Studio Code
1. open GitHub Desktop and click "Open in Visual Studio Code." This will open the main-web-redesign_draft repository in Visual Studio Code.

![](https://harvester.lib.uidaho.edu/assets/img/mainweb2.JPG)

### Step 3: navigate to the Special Collections section of files
1. open the "content" folder in the left-hand menu

![](https://harvester.lib.uidaho.edu/assets/img/overview1.JPG)

2. open the "special-collections" subfolder in the left-hand menu. All of the files in this subfolder are related to Spec webpages. 

![](https://harvester.lib.uidaho.edu/assets/img/overview2.JPG)

![](https://harvester.lib.uidaho.edu/assets/img/overview3.JPG)

### Step 4: update existing pages
1. if you simply need to update information on an existing page (for example, updating Reading Room hours), you'll just navigate to those pages, make your changes, hit `CTRL + S`, and run `jekyll s` in the terminal (like you would for the Harvester). This will take you to the library home page - you can navigate to the Spec home page like you normally would, or you can add `/special-collections/` to the end of the URL (so it would be http://127.0.0.1:4000/special-collections/). Preview your changes, and then push them (like you would for the Harvester). 
2. email both Evan and Olivia and let them know you pushed changes to the main-web-redesign_draft repository. They will make your changes live. (Unlike the Harvester, any changes to the main website must be approved by Evan and Olivia first, so they can catch any errors before going live.)

### Step 5: create new pages
1. if you want to create new pages that don't already exist, you need to create a new markdown file inside that "special-collections" subfolder of "content" and format the page how you want. Preview it in jekyll before pushing. 
2. if you want that new page to exist in the left-hand navigation menu on the Special Collection website, navigate to the "_data" folder in the left-hand menu of Visual Studio Code. Then navigate to the "config_pagesnav.yml" file inside that "_data" folder. Take a few moments to look at how the file is formatted - it's broken up into section (the top has the "About Section" and all of the dropdown menu items for that section). Remember that the green text are notes that the author wrote for other people to understand how the file is formatted. 
3. once you've familiarized yourself with the format, scroll down to the "SPEC section." Look at it against the current website navigation menu. How you want your newly-created page to be displayed in the nav menu will determine how you code it. 