# Welcome to the matterbridge wiki!

## Description
The goal of this project is to provide powerful, fast, enterprise integrations for [Slack](https://slack.com/) and [Mattermost](http://www.mattermost.org/) collaboration software, which is using a web server to handle the bridge.
This project is on top of the latest Scala technologies to provide powerful REST endpoints to fit all integrations in the future. It would be nice when some contributors work with it to make more and cool integrations for the users possible.

## Features
With the [akka.http](http://doc.akka.io/docs/akka/2.4.7/scala/http/index.html) framework you can build fast and powerful web applications.
When you deploy your application you can reach the REST endpoint at **http://your.domain/api/matterbridge**

### CodingLove
The coding love integration give you a random gif from [thecodinglove](http://thecodinglove.com)
On **/api/matterbridge** the service is waiting for a post request, which should at least look like this:
`user_name=Steve`
`command=/codinglove`
`text=funny gif`

The service is looking for a related gif and return when everything is OK with status code **200 OK**

The response is a json response which look like this:
`{`
`"response_type": "in_channel",`
    `"text": "After announcing that I quit\nhttp://tclhost.com/lX2hN8G.jpg\nSearched for hello world"`
`}`

### 9Gag
The 9Gag integration give you a specific gif from [9gag](http://9gag.com)
On **/api/matterbridge** the service is waiting for a post request, which should at least look like this:
`user_name=Steve`
`command=/ninegag`
`text=funny gif`

The service is looking for a related gif and return when everything is OK with status code **200 OK**

The response is a json response which look like this:
`{`
`"response_type": "in_channel",`
    `"text": "After announcing that I quit\nhttp://tclhost.com/lX2hN8G.jpg\nSearched for hello world"`
`}`

### Newsriver
The newsriver integration gives you the latest news around the world. At this time mattermost has no support for message attachments with slash commands. [Check this](https://docs.mattermost.com/developer/message-attachments.html)
For this integration you have to setup a incoming webhook, too.

On **/api/matterbridge** the service is waiting for a post request, which should at least look like this:
`user_name=Steve`
`command=/news`
`text=trump fool`

The service is looking for related news and return when everything is OK with status code **200 OK**
At this time there is a limit of maximum 10 news per request to prevent spamming.

The response is a json response which look like this:
`{`
`"response_type": "ephemeral",`
    `"text": "user _username_ searched for + number of messages found"`
`}`

The service is looking for the latest news about the given search command. When something was found the service response with message attachments on the incoming webhook address.
#### Important
You have to override the setting for the newsriver incoming webhook url:
`/.matter-bridge -Dmatterbridge.integrations.newsriver.incoming_token="<your incoming webhook url>"`

### Newsriver
The newsriver integration gives you the latest news around the world. At this time mattermost has no support for message attachments with slash commands. [Check this](https://docs.mattermost.com/developer/message-attachments.html)
For this integration you have to setup a incoming webhook, too.

On **/api/matterbridge** the service is waiting for a post request, which should at least look like this:
`user_name=Steve`
`command=/news`
`text=trump fool`

The service is looking for related news and return when everything is OK with status code **200 OK**
At this time there is a limit of maximum 10 news per request to prevent spamming.

The response is a json response which look like this:
`{`
`"response_type": "ephemeral",`
    `"text": "user _username_ searched for + number of messages found"`
`}`

The service is looking for the latest news about the given search command. When something was found the service response with message attachments on the incoming webhook address.
#### Important
You have to override the setting for the newsriver incoming webhook url:
`/.matter-bridge -Dmatterbridge.integrations.newsriver.incoming_token="<your incoming webhook url>"`


### Rss/Atom Feed Integration
The rss/atom integration allows you to crawl every 15 minutes rss content.
For this feature there is a new configuration section:
`    rss = [{`
      `url = "http://www.fbrssfeed.com/feed/5L2C8G7eoF1ihHlKpwuzvWgXPI40VdtNAyqmkjan"`
      `incoming_token = "https://hooks.slack.com/services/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"`
      `name = "Cafe Tapas"`
    `},{`
      `url = "http://stackoverflow.com/feeds/tag?tagnames=scala&sort=newest"`
      `incoming_token = "https://hooks.slack.com/services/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"`
      `name = "Stackoverflow Atom Feed"`
    `}]`

rss => Only namespace holder
rss.url = This is the url to retrieve the relevant informations
rss.incoming_token = The incoming token from mattermost/slack to post the new content
rss.name = Your custom name for the rss feed

Behind the scenes:
The service is looking every 15 minutes for new content. If something is new or updated then the service is posting it to mattermost/slack (Your incoming token configuration)


### Slack and Mattermost setup
Go to the slash command integrations
commmand=codinglove
url=http://your_server/api/matterbridge
method=POST
customized name/bot name=for example coding love
checkbox:show integration in autocomplete list=true/false your decision
Usage hint=Descripe here for what this integration stands for

***

## Integrations
1. thecodinglove.com => With this integration you can get random gifs when you define a slash command. (See *Usage*)
2. 9gag.com => 9gag gifs get cashed in the background. The user can retrieve a specific gif on the given search command.
3. newsriver => Searches for news around the world
4. rss/atom feed => configure your own rss atom feed reader
5. matterbridge => The matterbridge command gives the user the actual cache count of 9gag gifs

## Requirements
1. You need at least the Java JDK 8
2. A server which is powerful enough to handle the request from slack and mattermost (1x CPU 2GHz + 2GB Ram should be enough)

## Usage
1. Grab the latest release here
The release is a universal release which are working on Windows and Linux systems.
2. Extract the archive. In the /bin folder there are two files (**matter-bridge** and **matter-bridge.bat**)

### Linux
1. Make sure you are in the matterbridge path
for example `cd matter-bridge-1.0/bin`
2. Start matterbridge service
`./matter-bridge`
3. Now, the server should be online and listen on all **POST** actions at **PORT:9000** => for example yourdomain.com**/api/matterbridge**

### Windows
1. Make sure you are in the matterbridge path
`cd matter-bridge-1.0/bin`
2. Start matterbridge.bat service
`Double click on it or run it via console -> **matter-bridge.bat`
3. Now, the server should be online and listen on all **POST** actions at **PORT:9000** => for example yourdomain.com**/api/matterbridge**

## Configuration (Default values)
* http.host = "0.0.0.0" => the server ip you want to run the service (default: **localhost**)
* http.port = 9000 => the port for this service (default: **9000**)
* matterbridge.integrations.codinglove.command="codinglove" => the trigger command (default: **codinglove**)
* matterbridge.integrations.codinglove.response_type="in_channel" => the response type (default: **in_channel**) Change it to **ephemeral** to see the result only for the person which is triggering the hook
* matterbridge.integrations.ninegag.command="ninegag" => the trigger command (default: **ninegag**)
* matterbridge.integrations.ninegag.response_type="in_channel" => the response type (default: **in_channel**) Change it to **ephemeral** to see the result only for the person which is triggering the hook
* matterbridge.integrations.ninegag.max_gif_store=100000 => the maximum cache count for 9gag gifs (default: **100000**)
* matterbridge.integrations.newsriver.command="news" => the trigger command (default: **news**)
* matterbridge.integrations.newsriver.response_type="ephemeral" => the response type (default: **ephemeral**)
* matterbridge.integrations.newsriver.incoming_token=<incoming webhook url> => the incoming web hook url (default: **<your token here>**)
* matterbridge.command="matterbridge" => the trigger command (default: **matterbridge**) to retrieve the cache status
* matterbridge.response_type="ephemeral" => the response type (default: **ephemeral**)

Info: When you start the service you can override the configuration with the following command line
## Linux
`/.matter-bridge -Dhttp.port="80" -Dmatterbridge.integrations.codinglove.command="sample" -Dmatterbridge.integrations.codinglove.response_type="ephemeral"`

## Alternative
When you want to change the whole configuration file in _conf/application.conf_ then you can specify that configuration in the start up script:
`matter-bridge -Dconfig.file="../conf/application.conf"`