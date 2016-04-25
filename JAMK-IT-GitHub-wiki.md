## JAMK-IT Github?
[JAMK-IT Github](http://jamk-it.github.io) page is a collection of courses and showcases for JAMK University of Applied Sciences. It can be used as single point of entry for JAMK students and other people interested in JAMK-IT operations.

### Why GitHub?
GitHub is component used in the freemium licence model in training platform context. The freemium model utilizes [Focus production line](https://github.com/JAMK-IT/reference-product-line) that is a more polished version of the Corolla product line developed during the N4S program.

> Software development consists of many phases. It is better to work efficiently as a team and design and plan your intentions well rather than jump straight to work. In our work this has been allowed by wide variety of tools and components.

<img src="https://github.com/JAMK-IT/reference-product-line/raw/master/images/Focus_toolchain.png" alt="Focus product line" height="400px">

The tools and methods of working are based on the principles of Dev Ops and continuous integration.

## So whats so fancy then?
The repositories and wiki pages make it possible for teams to collaborate during all stages of the development, from planing to final release. This way students will learn the basic DevOps practices.

The repositories can be forked and then worked on by the student teams.
<img src="http://i.imgur.com/9BNlNAR.png" alt="Repository cloning" height="400px">

Each team can utilize their own [Focus production line](https://github.com/JAMK-IT/reference-product-line) and use the tools they best see fit. This lets them be more flexible and efficient.
<img src="http://i.imgur.com/il9QrGFg.png" alt="Own product lines" height="400px">

Teacher can still push new content and material to the original repository and the student may fetch new content from the upstream if they wish to do so. 

This also works the other way around. If the student teams spots something incorrect, has a better working method or found a new way of displaying data, they may submit a pull request to the upstream core repository. This way the course material never gets outdated as its always up to date with the latest practices and methods from the field.

> In learning you will teach, and in teaching you will learn.

## JAMK-IT page in general
For efficient management new courses and showcases can added or removed by simply editing the appropriate json formatted file in the `JAMK-IT.github.io` repository. The json format is very simple to understand and so it is really fast to make changes. For details about the format see the [technical part](#technical).

The general idea is to have a single point of entry for all JAMK-it courses and materials.
<img src="http://i.imgur.com/odDW973.png" alt="Own product lines" height="400px">

### Frontpage
The frontpage is just a simple landing page for users. This page displays the amount of courses and showcases listed in the json files.
<img src="http://i.imgur.com/DzV2a9n.png" alt="Frontpage" height="400px">

### Courses
Courses pages acts as a single point of entry for the courses and materials used in JAMK-IT. This way it is easy for the students to always find the most up to date material. They may come back to check on a course they took two years ago and read the most up-to-date information. No longer the course notes become obsolete!

The course pages also is a great way of browsing thought the courses JAMK-IT has to offer. Each course can utilize the `jamk_manifest.md` file in their own repository to display whatever they want in the informational popup when a user click on the course. The file, containing the info written in markup, will be automatically fetched from the course repository.
<img src="http://i.imgur.com/YHpQJj1.png" alt="Informative popup" height="400px">

### Showcases
The showcase page presents some of the great things accomplished by the students during the courses and highlights some JAMK-IT projects and thesis works.

##Technical
The basic site structure is just a simple set of html, css and js. The site is designed from scratch and utilizes flexbox for scale-ability. We also use jQuery to simplify the process of content fetching.

### JAMK-IT.github.io updating

The repository contains `showcases.json` and `courses.json` located under the `datacontent` folder.
These files are used to generated dynamic content to the website.

The contents for the small modal popup info windows for the courses are fetched from the target repository / website defined in the `url`. The site will automatically try to fetch a file called `jamk_manifest.md` from the url defined in the url of the repository. This kind of behavior only exist for the courses page. Showcases aren't usually managed by a person from the JAMK-IT organization so we want to avoid people from displaying unwanted content in the JAMK-IT github page context. The jamk manifest file can contain a custom url for forwarding the users to do different site than the default url defined in the courses.json by using a tag [target_url=http://example.com] anywhere in the jamk_manifest.md.

* **courses.json** uses the following format
```
{
	"repositories": [{
		"url": "https://github.com/JAMK-IT/IIZP2010-system-project",
		"name": "IIZP2010 Järjestelmäprojekti"
	}]
}
```

To add a new course you simply add the url of your repository in GitHub and the name you want to display the course in the JAMK-IT page with. The url doesnt need to be a GitHub repository; an external site may also be used, but then JAMK-IT wont be able to fetch fork and star count for that site.

* **showcases.json** uses the following format
```
{
	"showcases": [{
		"url": "http://n4sjamk.github.io/contriboard/",
		"name": "Contriboard",
        "description": "Digitize ideas together while brainstorming. Fast open-source...",
        "image_url": "https://example.com/showcaseimage.jpeg"
	}]
}
```

url: The location you want the users end up when they click on the showcase. This can be a repository, website or for example Youtube video.
name: The name you want to display on the showcases page.
description: The description you want to display on the showcases page.
image_url: Url to the image you want to display with this showcase item.
