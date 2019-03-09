We are migrating a website for a faculty member in the music school. The website is a teaching tool, containing text, images, and audio. The website will be migrated to [Hugo](https://gohugo.io/). The images and the audio will be uploaded to [Arch](http://arch.library.northwestern.edu/). 

Website to get/pull down/copy and paste the data:
http://faculty-web.at.northwestern.edu/music/gjerdingen/partimenti/

## Creating Markdown Files

Hugo websites build HTML pages from Markdown files. Markdown files have the `.md` file extension. All of the files are contained in the [`content`](https://github.com/nulib/monuments/tree/master/content) folder. Markdown is a plain-text formatting syntax for the body text of web pages. For this project, we will need to create markdown pages for each page that contains musical notation. 

In Hugo, the markdown files contain [TOML](https://learnxinyminutes.com/docs/toml/) front-matter. This is where the page's metadata will be contained, such as the title and page layout.

The top of each markdown (`.md`) file should look like this:
```
+++
title = "4ths Prepared by 8vas"
weight = 1101
+++
```
This tells Hugo that the markdown file's title is "4ths Prepared by 8vas" and that it should be given a page weight of "1101". Page weights set the order in which the page will appear. Because this is a tutorial website, page order is very important.

Here's an [example of a page](http://faculty-web.at.northwestern.edu/music/gjerdingen/partimenti/collections/Durante/regole/01DurReg/01DurReg.htm) that highlights the HTML text and the Image:

![image](https://user-images.githubusercontent.com/24395592/53522370-d8061880-3a9f-11e9-87bd-25e474351ea0.png)

For every page, we need the **HTML text** and the **image** represented in markdown. Both of these elements will appear beneath the `+++` that closes the front-matter section of the file. Here's how the markdown version of the above page will look:
```
+++
title = "4ths Prepared by 8vas"
weight = 1101
+++

## Prima formazione della 4a la quale nasce dall' 8a. 

First preparation of the 4th, which stems from the 8va.

![4ths Prepared by 8vas](/durante/regole/01DurReg.jpg)
```
We need this for every page that contains musical notation.

Here's an example of the how the markdown page will be rendered with HTML and CSS:

![image](https://user-images.githubusercontent.com/24395592/53530616-0858b180-3ab6-11e9-9e6c-577cdfa93c85.png)

## Guidelines
### Content Organization
We want the `content` folder to mimic the [collections page](http://faculty-web.at.northwestern.edu/music/gjerdingen/partimenti/collections/index.htm) of the source website as much as possible. Here's the folder nesting for the Durante section:
```
content/
  durante/
    regole/
      _index.md
      4ths-8vas.md
      ...
    numerati/
      _index.md
      ...
    diminuiti/
      _index.md
      ...
```
### _index.md pages
Hugo pays special attention to directory structures. The homepage of any section or subsection of the site does not need any special file name. It should be named `_index.md`. Hugo will then look at that file's directory and the file will inherit the directory's title. For example, the `_index.md` file that lives in the `/durante/` folder will be given the `/durante/` URL on the finished website. 

### Weights
Here's how weights should be assigned individual markdown files in the `weight = xxxx` field:

| Content Folder | Weight |
| -------------- | ------ |
| about | 1xxx |
| durante | 2xxx |
| fenaroli | 3xxx |
| greco | 4xxx|
| leo | 5xxx |
| paisiello | 6xxx |
| scarlatti | 7xxx |
| cotumacci | 8xxx |
| fago | 9xxx |
| furno | 10xxx |
| insanguine | 11xxx |
| mattei | 12xxx | 
| sala | 13xxx | 
| tritto | 14xxx |

Each subsection should be given a number for the next digit. For example, here are the subsection weights for `durante`:

| Subsection | Weight |
| ---------- | ------ |
| regole | 21xx |
| numerati | 22xx |
| diminuiti | 23xx |

And so on and so forth.

## Images
for all of the 
(/img/durante/01DurReg.jpg) << --
you have to copy and paste this, and the way to do this is when you click on the image, right click and open in new URL. then you copy and paste the url but only the latter sections.

Here is the image path:
```
(/img/[filename].jpg)
```