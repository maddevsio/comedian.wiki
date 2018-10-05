## The roadmap

### Bot
- [x] Store accepted messages to bot in the database
- [x] Add user for daily standup reminders with slash command
- [x] Remove user from daily standup reminder with slash command
- [x] Add standup time with slash command
- [x] Remove standup time with slash command
- [x] Remind user to write standup via private message 
- [x] add a check when adding a user, if the stand-up time is not specified, write that you need to specify it 
- [x] add a check when adding a stand-up time, that no one has yet been added 
- [x] when deleting stand-up time, notify that in this chat there are users who write standups 
- [x] Remind all users in channel to write standup with user's tag
- [x] duplicate the message about the standup in 30 minutes with tagging users who did not write standup
- [x] send a message to the manager at 5 pm that someone did not write the standup 
- [x] Standup reports
	- [x] all standups key username
	- [x] all standups key project
	- [x] all standups key username+project
- [x] Configure superusers with config file or env variables
- [x] Get all users in slack's organization and sync it with users in database
- [x] Make research: is it possible to show the certain commands to the certain user
- [x] Create a docker-compose.yml
- [x] Setup reminders when bot starts
- [x] Setup reminders when we add new reminder on a channel
- [x] Get standup messages without mentioning bot user
- [x] Set up multilang option for Comedian (En + Ru)
- [x] Get task worklogs from JIRA
- [x] Get data from Gitlab