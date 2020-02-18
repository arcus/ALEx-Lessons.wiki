Programmatically, curricula are simply markdown documents that can be dynamically rendered within a Shiny app. We use these documents to present information that organizes lessons together. We also use them to provide stand alone concepts at the beginning or end of a lesson plan. 
1. Create a new .Rmd or .md file in the https://github.com/ianmcampbell/Curricula repo.
2. Add a new line to the CurriculaTable.csv file in the https://github.com/ianmcampbell/Curricula repo.
    * Note that the file name is preceded by the curricula/ subdirectory. 
    * Filenames are case sensitive. 
    * If your curriculum does not require any links to modules, add the code `“100”` for no modules to the “default_modules” column. 
    * If you wish to supply default modules, add them as 3 integer numbers separated by commas and enclosed in quotation marks. Example: `“102,872,128”`. 
    * Ensure no quotation marks nor extra commas or spaces are added.
3. Commit the changes to the master branch of the https://github.com/ianmcampbell/Curricula repo.
4. Log in to one of the CHOP servers:
   * The development ("dev") server is `reslnarcusedu01.research.chop.edu`. You can update this server any time you like.    
   * The operations ("ops") server is `reslnarcedup01.research.chop.edu` or `alex.arcus.chop.edu`. Do not log in to this server unless you have checked with the project owner first. Currently that is Sheila Braun.
5. Change to the shiny user using the following command `sudo su shiny`
6. Execute the following code to download the new curricula file and updated CurriculumTable.csv to the server: `curl https://codeload.github.com/ianmcampbell/Curricula/tar.gz/master | tar -C /srv/shiny-server/Personalized-Learning-Plan/curricula/ -xz --strip=1 Curricula-master/`