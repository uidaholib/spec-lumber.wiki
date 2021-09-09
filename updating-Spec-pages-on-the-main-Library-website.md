### checklist for updating Spec pages on the main Library website

- step 1
- step 2

---

### Step 1: fetch origin from the main-web-redesign_draft repository in GitHub Desktop
1. open GitHub Desktop
2. set "Current Repository" to "main-web-redesign_draft"
3. click "fetch origin"

[insert image]

### Step 2: open Visual Studio Code
1. open GitHub Desktop and click "Open in Visual Studio Code." This will open the main-web-redesign_draft repository in Visual Studio Code.

### Step 3: navigate to the Special Collections section of files
1. open the "content" folder in the left-hand menu
2. open the "special-collections" subfolder in the left-hand menu. All of the files in this subfolder are related to Spec webpages. 

### Step 4: update existing pages
1. if you simply need to update information on an existing page (for example, updating Reading Room hours), you'll just navigate to those pages, make your changes, hit `CTRL + S`, and run `jekyll s` in the terminal (like you would for the Harvester). This will take you to the library home page - you can navigate to the Spec home page like you normally would, or you can add `/special-collections/` to the end of the URL (so it would be http://127.0.0.1:4000/special-collections/). Preview your changes, and then push them (like you would for the Harvester). 
2. email both Evan and Olivia and let them know you pushed changes to the main-web-redesign_draft repository. They will make your changes live. (Unlike the Harvester, any changes to the main website must be approved by Evan and Olivia first, so they can catch any errors before going live.)

### Step 5: create new pages
1. if you want to create new pages that don't already exist, 