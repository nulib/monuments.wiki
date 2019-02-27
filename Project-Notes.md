We are migrating a website for a faculty member in the music school. The website is a teaching tool, containing text, images, and audio. The website will be migrated to [Hugo](https://gohugo.io/). The images and the audio will be uploaded to [Arch](http://arch.library.northwestern.edu/). 

## Creating Markdown Files

Hugo websites build HTML pages from Markdown files. Markdown files have the `.md` file extension. All of the files are contained in the [`content`](https://github.com/nulib/monuments/tree/master/content) folder. Markdown is a plain-text formatting syntax for the body text of web pages. Here's an [interactive tutorial](https://dillinger.io/) to test out its functionality. For this project, we will need to create markdown pages for each page that contains musical notation. 

In Hugo, the markdown files contain [TOML](https://learnxinyminutes.com/docs/toml/) front-matter. This is where the page's metadata will be contained, such as the title and page layout.

The top of each markdown (`.md`) file should look like this:
```
+++
title = "4ths Prepared by 8vas"
weight = 1101
+++
```
This tells Hugo that the markdown file's title is "4ths Prepared by 8vas" and that it should be given a page weight of "1101". Page weights set the order in which the page will appear. Because this is a tutorial website, page order is very important.

Here's an example of a page that highlights the HTML text and the Image:

![image](https://user-images.githubusercontent.com/24395592/53522370-d8061880-3a9f-11e9-87bd-25e474351ea0.png)

For every page, we need the **HTML text** and the **image** represented in markdown. Both of these elements will appear beneath the `+++` that closes the front-matter section of the file. Here's how the markdown version of the above page will look:
```
+++
title = "4ths Prepared by 8vas"
weight = 1101
+++
Prima formazione della 4a la quale nasce dall' 8a. First preparation of the 4th, which stems from the 8va.
```
