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
The newsriver integration gives you the latest news around the world. This integration only works with slack. At this time mattermost has no support for message attachments with slash commands. [Check this](https://docs.mattermost.com/developer/message-attachments.html)

On **/api/matterbridge** the service is waiting for a post request, which should at least look like this:
`user_name=Steve`
`command=/newsriver`
`text=trump fool`

The service is looking for related news and return when everything is OK with status code **200 OK**
At this time there is a limit of maximum 5 news per request to prevent spamming.

The response is a json response which look like this:
`{`
`"response_type": "in_channel",`
    `"text": "$3-4 Decaf. What the Fuck... - I, Anonymous Blog\nhttp://www.portlandmercury.com/i-anonymous-blog/2016/07/27/18423603/3-4-decaf-what-the-fuck\nhttp://www.portlandmercury.com/images/mobile/touchicons/touch-icon-ipad-retina.png\nDiscover Date: 2016-07-27T18:55:45.267+0000\nWho the fuck is Masud Akbarzadeh?!\nhttp://www.radioeins.de/programm/sendungen/mofr1921/archiv/who-the-fuck-is-masud-akbarzadeh.html\nhttp://www.radioeins.de/content/dam/rbb/rad/bilder0/201607/masud_11.jpg.jpg/rendition=original.jpg\nDiscover Date: 2016-07-27T18:50:35.075+0000\nOfficer Who Killed Hostage Said, \"FUCK THAT! I Could Care Less Right Now If He Sits There and Dies.\"\nhttp://www.copblock.org/163654/officer-who-killed-hostage-said-fuck-that-i-could-care-less-right-now-if-he-sits-there-and-dies/\nhttp://www.copblock.org/wp-content/uploads/2016/07/SWAT-Wrong-Address-Pittsburgh.jpg\nDiscover Date: 2016-07-27T17:51:41.583+0000\nnull mad as fuck - Pastebin.com\nhttp://archive.is/s43Pc\nhttp://archive.li/s43Pc/bb03ace87a41dcd8eb66db03eaf538f0707e0700/scr.png\nDiscover Date: 2016-07-27T12:51:15.541+0000\nBarack Obama rappt »Fuck Donald Trump« von YG // Video\nhttp://juice.de/barack-obama-rappt-fuck-donald-trump-von-yg-video/\nhttp://juice.de/wp-content/uploads/Obama.jpg\nDiscover Date: 2016-07-27T11:36:14.471+0000\n"`
`}`

### Matterbridge
The matterbridge integration give you the current caching status of the 9gag gifs.
On **/api/matterbridge** the service is waiting for a post request, which should at least look like this:
`user_name=Steve`
`command=/matterbridge`
`text=some text -> will be ignored`

The service is looking for the 9gag gif count and return when everything is OK with status code **200 OK**

The response is a json response which look like this:
`{`
`"response_type": "in_channel",`
    `"text": "9gag gif count + last gif url"`
`}`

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
3. matterbridge => The matterbridge command gifs the user the actual cache count of 9gag gifs

## Requirements
1. You need at least the Java JDK 8
2. A server which is powerful enough to handle the request from slack and mattermost (1x CPU 2GHz + 2GB Ram should be enough)

## Usage
1. Grab the latest release here
The release is a universal release which are working on Windows and Linux systems.
2. Extract the archive. In the /bin folder there are two files (**matter-bridge** and **matter-bridge.bat**)

### Linux
1. Make sure you are in the matterbridge path
`cd matter-bridge-1.0/bin`
2. Start matterbridge service
`./matter-bridge`
3. Now, the server should be online and listen on all **POST** actions at **PORT:9000** => for example yourdomain.com**/api/matterbridge**

### Windows
1. Make sure you are in the matterbridge path
`cd matter-bridge-1.0/bin`
2. Start matterbridge.bat service
`Double click on it or run it via console -> **matter-bridge.bat`
3. Now, the server should be online and listen on all **POST** actions at **PORT:9000** => for example yourdomain.com**/api/matterbridge**

## Configuration
* http.host = "0.0.0.0" => the server ip you want to run the service (default: **localhost**)
* http.port = 9000 => the port for this service (default: **9000**)
* matterbridge.integrations.codinglove.command="codinglove" => the trigger command (default: **codinglove**)
* matterbridge.integrations.codinglove.response_type="in_channel" => the response type (default: **in_channel**) Change it to **ephemeral** to see the result only for the person which is triggering the hook
* matterbridge.integrations.ninegag.command="ninegag" => the trigger command (default: **ninegag**)
* matterbridge.integrations.ninegag.response_type="in_channel" => the response type (default: **in_channel**) Change it to **ephemeral** to see the result only for the person which is triggering the hook
* matterbridge.integrations.ninegag.max_gif_store=100000 => the maximum cache count for 9gag gifs (default: **100000**)
* matterbridge.command="matterbridge" => the trigger command (default: **matterbridge**) to retrieve the cache status
* matterbridge.response_type="ephemeral" => the response type (default: **ephemeral**)

Info: When you start the service you can override the configuration with the following command line
## Linux
`/.matter-bridge -Dhttp.port="80" -Dmatterbridge.integrations.codinglove.command="sample" -Dmatterbridge.integrations.codinglove.response_type="ephemeral"`