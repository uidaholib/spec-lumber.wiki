### how to fill the Lumber spreadsheet
These are instructions for student workers or new folks working in the [Lumber spreadsheet](https://docs.google.com/spreadsheets/d/1xWchO9307LPl_M6xZy00ttSFlqHV5UXS27k8EnrCOC0/edit?usp=sharing)!

---

### Fields

- **objectid**: REQUIRED. This is an artificial identification system. It should be "lumber###" (or however many numbers there are) and it cannot duplicate an existing identification number. Best practice is to look at the last one and follow the sequence to the next number.

- **filename**: REQUIRED. This should be the name of the object file added to the repository. Best practice is to copy/paste the file name directly from the file itself, into this cell of the spreadsheet. **The file extension must be included (ex. jpg, pdf).**
     * NOTE: if your images are .tiff or anything other than .jpg, you **must** add the filename extension as .jpg in the metadata sheet because jpgs will be generated when you run the `rake generate_derivatives` command. Failing to do this can lead to broken images in the jekyll preview and live Harvester.
     * NOTE: file names cannot contain any spaces, or the `rake generate_derivatives` command will not work.
     * NOTE: file naming best practice includes only using lowercase letters, and using descriptive naming (i.e. `pg83-folder2-item5`).

- **source**: OPTIONAL BUT RECOMMENDED. This is the collection the digital object came from. Best practice is to include the collection number and brief title excluding date (i.e. `MG 48 (Pontiac Mining Company Records)` or `PG 83 (George W. Tabor Photographs)`).
 
- **title**: REQUIRED. This is the descriptive title of the image. Typically, this information can be found in the contentdm item page, or written somewhere on the physical item itself. If this is a never-before scanned item without physical writing, create your own descriptive title by asking yourself: If you were to describe this image to someone who's never seen it, how would you describe it? (ex. "Cheerleaders at football game" is more descriptive than just "cheerleaders" or "football game." The person reading the description alone should be able to picture the image in their mind based on your description.)

- **date**: REQUIRED. This is the date that the object was originally created. Format the date as month/day/year with as much information as you have. If there is no date, make your best approximation and write "yes" in the next field. If you don't feel comfortable making an approximation, write "undated" and "yes" in the next field.

- **date is approximate**: REQUIRED. Is the date in the prior field approximate?

- **creator**: OPTIONAL. This is who (or what entity) originally created the object.
 
- **description**: OPTIONAL. This is if there's any extra information about the item that wasn't appropriate to be included in the title. (ex. if the title is "Main Street, Moscow" the description might include "barber shop, national bank, and Elk's Club buildings in foreground")

- **subject**: REQUIRED. This is any subject terms from the [Getty Art and Architecture Thesaurus](https://www.getty.edu/research/tools/vocabularies/aat/). Use the simplest form of any subject, limiting to one word only (ex. "buildings" instead of "brick buildings"). This allows users to browse images in bulk based on their associated subjects and keywords.
 
- **location**: OPTIONAL.
- **latitude**: OPTIONAL.
- **longitude**: OPTIONAL.
- **identifier**: OPTIONAL BUT RECOMMENDED. 
- **type**: REQUIRED.
- **format**: REQUIRED.
- **language**: REQUIRED.
- **rights**: REQUIRED.
- **rightsstatement**: REQUIRED.
- **youtubeid**: OPTIONAL.
- **blogtitle**: OPTIONAL BUT RECOMMENDED.
- **blogposts**: OPTIONAL BUT RECOMMENDED.