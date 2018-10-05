## Create new App at api.slack.com
* Go https://api.slack.com/apps and press "create new app"
* Choose app name and slack workspace where you want to install comedian
* Add and configure all slash commands from README.md (https://github.com/maddevsio/comedian). Please, pay attention to escape characters option! 
* In OAuth & Permissions, find Scopes (scroll down), add admin scope to bot and then press "Install App" button. Authorize app for your slack (you need to have admin rights to do that)
* After installation go to "Bot Users" tab, add new bot user and reinstall comedian!

## Save all needed data
* In OAuth & Permissions tab copy Bot User OAuth Access Token
* Choose superadmin(manager) in your slack work space, save his/her ID (go to user's profile and in URL)
* Choose channel where Comedian will send daily reports and save its ID (find it in URL in channel)

## Deploy Comedian to your webserver 

* Add and configure docker-compose.yml file at your server. Make sure your have https protocol
* Configure all env variables at your docker-compose file.
* Run `docker-compose up`
* If you (as super admin) received message from comedian, it means that it works! Congratulations!

## Use slash commands

* Go to your workspace, add Comedian to a channel and try to use slash commands.  
* If they work, everything works correctly, if not, check endpoint configuration with your server admin.
 
Each time Comedian restarts, it scans slack workspace users and add or remove according to changes. It also automatically assigns workspace admins as Comedian admins. 

In case of any problems, do not hesitate to contact Anatoliy at: fedorenko.tolik@gmail.com +996 552 229 805 /  @anatoliyfedorenko (telegram)
