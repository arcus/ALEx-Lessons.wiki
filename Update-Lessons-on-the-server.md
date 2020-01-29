1. Log in to one of the CHOP servers:
   * The development ("dev") server is `reslnarcusedu01.research.chop.edu`
   * The operations ("ops") server is `reslnarcedup01.research.chop.edu` or `alex.arcus.chop.edu` (both names point to the same server)

2. Type the following lines one by one, giving each one sufficient time to execute:
     >`sudo su shiny`      
     >`git -C /srv/shiny-server/ModuleTable reset --hard origin/master`     
     >`git -C /srv/shiny-server/ModuleTable pull`     
     >`git -C /srv/shiny-server/Lessons/ reset --hard`     
     >`git -C /srv/shiny-server/Lessons/ pull`     
     >`ln -s /srv/shiny-server/Lessons/* /srv/shiny-server`   
     >`exit`       

3. `cd /srv/shiny-server/`

4. `ls -l`

5. Confirm that the dates are updated as of today. 