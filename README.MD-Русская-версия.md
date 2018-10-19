# Comedian

Стендап бот для Slack

Цель проекта - автоматизация ежедневных ремоут стендап встречь 

![](https://travis-ci.org/maddevsio/comedian.svg?branch=master)
[![Coverage Status](https://coveralls.io/repos/github/maddevsio/comedian/badge.svg)](https://coveralls.io/github/maddevsio/comedian)
[![Go Report Card](https://goreportcard.com/badge/github.com/maddevsio/comedian)](https://goreportcard.com/report/github.com/maddevsio/comedian)
[![MIT Licence](https://badges.frapsoft.com/os/mit/mit.svg?v=103)](https://opensource.org/licenses/mit-license.php)
[![](https://godoc.org/github.com/maddevsio/comedian?status.svg)](https://godoc.org/github.com/maddevsio/comedian)

## Как Комедиан может помочь вам тратить меньше времени на ремоут стендап встречи?

Для начала вам нужно начать проводить ремоут стендап встречи в Slack. Установите Комедиана в соотвествии с инструкциями ниже. Создаёте канал для стендапов. Затем начинайте писать стендапы с тэгом комедиана или хэштэгом #standups в следующем формате:

1. Что я делал вчера
2. Что я буду делать сегодня
3. С какими трудностями я столкнулся

Комедиан уведомляет о необходимости писать стендапы, сохранит стендапы если они написаны по формату, а также предоставит вам отчеты о стендапах 

## Установка

Инструкции ниже помогут вам поднять проект локально. Выполните следующие команды: 

```
mkdir -p $GOPATH/src/github.com/maddevsio/
cd $GOPATH/src/github.com/maddevsio/
git clone https://github.com/maddevsio/comedian
```
Создайте публичный HTTPS линк для Комедиана через [ngrok](https://ngrok.com/product)

Создайте "app" в Slack: https://api.slack.com/apps
В списке приложений сверху слева выберите ваше приложение
В меню слева выберите вкладку "Slash Commands".

Настройте следующие слэшкоманды (Request URL для всех команд: ```http: // <ngrok https URL> /commands ``` ):

| Name | Hint | Description | Escape option |
| --- | --- | --- | --- |
| /admin_add | @user | Adds a new admin | V |
| /admin_remove | @user | Removes an admin | V |
| /admin_list | - | Lists all admins | - |
| /pm_add | @user | Adds a new PM | V |
| /pm_remove | @user | Removes an PM | V |
| /pm_list | - | Lists all PMs | - |
| /comedian_add | @user | Adds a new standuper | V |
| /comedian_remove | @user | Removes a standuper | V |
| /comedian_list | - | Lists all standupers | - |
| /standup_time_set | hh:mm | Set standup time | - |
| /standup_time | - | Show standup time in current channel | - |
| /standup_time_remove | - | Delete standup time in current channel | - |
| /timetable_set | @user1 @user2 on mon tue at 14:02 | Set individual standup time | V |
| /timetable_show | @user1 @user2 | Show individual standup time for users | V |
| /timetable_remove | @user1 @user2  | Delete individual standup time for users | V |
| /report_by_project | #channelID 2017-01-01 2017-01-31 | gets all standups for specified project for time period | - |
| /report_by_user | @user 2017-01-01 2017-01-31 | gets all standups for specified user for time period | - |
| /report_by_project_and_user | #project @user 2017-01-01 2017-01-31 | gets all standups for specified user in project for time period | - |

Выберите "Bot users" в меню.
Создайте нового бот пользователя
Установите бота в Slack 

Во вкладке "OAuth & Permissions" скопируйте Bot User OAuth Access Token ("xoxb-___________________")

Добавьте токены и дополнительные настройки в ваш docker-compose.yml 

Выполните:
```
sudo make
docker-compose up
```

Вы можете прочитать другие инструкции в [Comedian Wiki](https://github.com/maddevsio/comedian/wiki)

При использовании Комедиана, вы можете пользоваться контенерами из [DockerHub](https://hub.docker.com/r/anatoliyfedorenko/comedian/tags/) 

## Team Monitoring 
Примите во внимание то, что сервис Team Monitoring разрабатывается для внутреннего пользования Mad Devs, соотвественно, при настройке Комедиана вы можете отключить этот сервис в переменных окружения.

Переменные для использования Team Monitoring:
```
COMEDIAN_ENABLE_TEAM_MONITORING=false
COMEDIAN_COLLECTOR_TOKEN=_______________________
COMEDIAN_COLLECTOR_URL=_________________________
```