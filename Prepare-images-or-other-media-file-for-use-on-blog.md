To prep media for the blog, it should be put into the "objects/archives" folder to ensure the correct access files are generated and the preservation files are captured:

1. Scan, copy, or create object files. Newly scanned materials should be in TIFF format. Create PDF in advance if necessary. 
2. Check object filenames. They should be lowercase with no spaces or weird characters. Dash `-` or underscore `_` are okay.
3. Open the spec-lumber folder on your local computer. 
4. Drag/copy the new objects you plan on adding into the folder "objects/archives" (inside the spec-lumber folder). 
5. Open spec-lumber using Visual Studio Code and open your integrated terminal (alternatively open a terminal in the "spec-lumber" folder)
6. Type the command `rake generate_derivatives`
    - The task will check the "objects/archive" folder (NOT the "objects" folder!)
    - For each file in "objects/archive" it will copy new objects into "objects" for access, converting TIFF into JPG and leaving other files as is. (ALL filenames will be lowercased!) 
    - For each TIFF, JPG, PNG, and PDF it will create a small and thumb jpg in "objects/small" and "objects/thumbs" folders
    - Messages will be printed out in your terminal for every object processed
7. Once the rake task is complete, copy the entire batch of new files to the Webpages directory on the S: drive. Your local "objects" folder will match the layout of the Shared drive folder "S:\Webpages\Library\spec\harvester\objects". You should be able to drag/copy the whole folder over and then merge it into the Webpages version.
8. Done! Your files are now on the live web for the blog.

The "S:\Webpages\Library\spec\harvester\object\archives" will be periodically copied to Digital archives drive for preservation.