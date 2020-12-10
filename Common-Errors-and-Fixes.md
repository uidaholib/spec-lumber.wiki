### unable to run jekyll s

***


**Error:** when you open the terminal and attempt to run jekyll and it gives you an error that says "Could not find gem 'jekyll-paginate x64-mingw32' in any of the gem sources listed in your Gemfile. (Bundler::GemNotFound)"

**Solution:** type "bundle update" into the terminal and hit Enter. Then, try to run jekyll again - it should work now.

**Other Solution:** instead of jekyll s, type `bundle exec jekyll s` -- that will let the bundler run the repository with the specific plugins needed. 

### unable to generate derivatives

***


**Error:** when you open the terminal and attempt to generate derivatives, it gives you an error.

**Solution:** make sure the file names of the images do not contain any spaces or dashes (underscores are allowed)

### PDF include doesn't work

***


**Error:** you added an include to a PDF but when you preview the post in Jekyll, it doesn't show up.

**Solution:** the PDF will not show up in the test server (just running Jekyll s). It will only appear once it's live on the harvester.lib.uidaho.edu site.