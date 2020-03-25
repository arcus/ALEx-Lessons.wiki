### Use this to update lessons on either the dev or the ops server. It does not alter any apps on the target server and can be safely used for either the dev or the ops server.

1. Log in to one of the CHOP servers:
   * The development ("dev") server is `reslnarcusedu01.research.chop.edu`. You can update this server any time you like.    
   * The operations ("ops") server is `reslnarcedup01.research.chop.edu` or `alex.arcus.chop.edu`. Do not log in to this server unless you have checked with the project owner first. Currently that is Sheila Braun.

2. Type the following lines one by one, giving each one sufficient time to execute. Don't worry about the `failed to create` messages.     
     >`sudo su shiny`      
     >`git -C /srv/shiny-server/ModuleTable reset --hard origin/master`      
     >`git -C /srv/shiny-server/ModuleTable pull`      
     >`git -C /srv/shiny-server/Lessons/ reset --hard origin/master`        
     >`git -C /srv/shiny-server/Lessons pull`        
     >`ln -s /srv/shiny-server/Lessons/* /srv/shiny-server`

5. Confirm that the dates are updated as of today.

6. If all is well, `exit`.

7. If you have admin privileges on the other server, repeat this process for it. Otherwise—you're all set!