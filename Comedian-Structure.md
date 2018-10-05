Comedian project consist of the following main packages:

/api - provides all methods to interact with slash commmands configured for comedian

/chat - uses slack APIs to interact with chat (send and handle messages, different events, etc.)

/config - contains all configuration for chatbot + translation files and logic

/migrations - All migration files

/model - contains all the models needed for chatbot + different methods of the models

/notifier - everything related to reminders, notifications and warnings

/reporting - package with reporting functionality

/storage - all the methods related to interaction with databases 

/teammonitoring - functionality related to external service - "teammonitoring". Currently this includes collector parsing logic

/utils - all helper functions that does not require any other package to run

/vendor stores all the packages and libraries needed to run comedian. Created by GO dependancy manager "dep"