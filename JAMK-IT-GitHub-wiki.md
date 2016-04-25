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

## Inner workings of the website
For efficient management new courses and showcases can added or removed by simply editing the appropriate json formatted file in the `JAMK-IT.github.io` repository. The json format is very simple to understand and so it is really fast to make changes. For details about the format see the [technical part]().

The general idea is to have a single point of entry for all JAMK-it courses and materials.

### Frontpage
The frontpage is just a simple landing page for users. This page displays the amount of courses and showcases listed in the json files.

### Courses
Courses pages acts as a single point of entry for the courses and materials used in JAMK-IT. This way it is easy for the students to always find the most up to date material. They may come back to check on a course they took two years ago and read the most up-to-date information. No longer the course notes become obsolete!

The course pages also is a great way of browsing thought the courses JAMK-IT has to offer. Each course can utilize the `jamk_manifest.md` file in their own repository to display whatever they want in the informational popup when a user click on the course. The file, containing the info written in markup, will be automatically fetched from the course repository.
<img src="http://i.imgur.com/YHpQJj1.png" alt="Informative popup" height="400px">

### Showcases
The showcase page presents some of the great things accomplished by the students during the courses and highlights some JAMK-IT projects and thesis works.