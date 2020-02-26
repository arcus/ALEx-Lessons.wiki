# Under the Hood
This diagram shows the relationship between the key software that make up the core functionality of ALEx. 

[![](https://raw.githubusercontent.com/ianmcampbell/Arcus-Modular-Education-Support-System-Setup/master/ALEx-Core-Functionality.png)](https://raw.githubusercontent.com/ianmcampbell/Arcus-Modular-Education-Support-System-Setup/master/ALEx-Core-Functionality.png)

## Shiny Server
The software that actually makes the content available, manages simultaneous connections and ensures security of the server is (Shiny Server)[https://rstudio.com/products/shiny/shiny-server/]. Due to design decisions of this open source software, web apps can only be served from a single directory on the filesystem. We use the default `/srv/shiny-server/` location.

## Public GitHub.com Repository
The lesson content is stored on a public GitHub.com repository [github.com/arcus/ALEx-Lessons](https://github.com/arcus/ALEx-Lessons/) (this repository). During server setup the content of the master branch of arcus/ALEx-Lessons is cloned using [git](https://git-scm.com/). Updates to content are made at a later time by issuing a `git pull` command. 

## /Lessons directory
The lesson content is cloned from the public GitHub.com repository into /srv/shiny-server/Lessons/. Because of the aforementioned limitations on page service by Shiny Server, the lesson content is symbolically linked (with `ln -s`) during server setup and also whenever new content is pulled. 

## ModuleTable Repository
Metadata about available lessons is stored in a flat text file, `ModuleTable.csv`. This file is stored in a public GitHub.com repository [ianmcampbell/ModuleTable](https://github.com/ianmcampbell/ModuleTable). During server setup the content of the master branch of ianmcampbell/ModuleTable are cloned using git. Updates to the table are made at a later time by issuing a `git pull` command. 


## Apache Proxy
Shiny Server listens on a non-standard port. An Apache server provides a proxy pass through that redirects the top level domain to the appropriate port. 

## Helper Shiny Apps
Some ALEx functionality is provided by custom web applications that are implemented in Shiny. They include the [Lesson Catalog](https://alex.arcus.chop.edu/Catalog/). These apps are stored in a public GitHub.com repository, [ianmcampbell/Arcus-Modular-Education-Support-System](https://github.com/ianmcampbell/Arcus-Modular-Education-Support-System). These apps change infrequently and are added at server setup via `curl`. 
