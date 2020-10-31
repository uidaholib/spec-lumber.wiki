1. If necessary, [prepare images or other media file for use on blog](Prepare-images-or-other-media-file-for-use-on-blog). [Generate derivatives, deposit files in shared drive)
2. If necessary, [add items to the Harvester collection spreadsheet](https://github.com/uidaholib/spec-lumber/wiki/Add-items-to-the-harvester-collection). 
3. Create a new post by typing the following rake task into the commandline --> `rake new_post title="a title for the blog post"`
  - This will create a new markdon (.md) file in the _posts director with a title and date assigned.  
  - You can also add these other variables into the rake task `tags`, `cover-image`, and `subtitle`
  - full example: `rake new_post title="Don't you Forget Your Mask" tags="['masks', 'spanish flu']" cover_image="lumber014" subtitle="keep it 
  - If there are any issues, you'll get a notification in the command line. 
4. Check the new post you've created in 
5. Write your content in the markdown file. 
  - *NOTE:* If you're importing the content from Word, make sure and clean it first. [Here's a text cleaner](https://jhy.io/tools/convert-word-to-plain-text)
6. If you want to add images or other features in the text, check here for your options. 
7. Check your post using the jekyll test server
8. Commit your changes ince everything looks good and all the links and images are working
9. Push your changes to the GitHub repository. 
10. Your new post should be live within a couple of minutes.