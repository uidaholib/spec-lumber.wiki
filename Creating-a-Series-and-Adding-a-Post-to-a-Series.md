### Creating a Series

To create a series, you need to create a new Markdown file in the _series folder. Just copy one of those included, then fill it out with your new information. 

**The File must be named with proper naming conventions!! This means, no spaces or weird characters and the filename should be all lowercase -- i.e. `wildernesswednesdays.md` **

Here's how one looks: 

```
---
title: Wilderness Wednesday
permalink: /series/wildernesswednesdays.html
series: Wilderness Wednesday
---
```

### Connecting a Post to a Series

Make sure that your posts that you want included match their `categories` variable with the `series` here. So, for instance, if you want to connect with the series defined above, your post will need to have this in the frontmatter: 

```
categories: [Wilderness Wednesday]
```