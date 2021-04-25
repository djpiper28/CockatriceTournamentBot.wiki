# Welcome to the CockatriceTournamentBot wiki!

# Bot setup
## Interfacing with the bot
The bot will host an https server (with self signed keys probably) and apps that
interface with the bot will use that to connect and send commands which will then
get a response (see src/helppage.gen.html for details). A sample implementation is
in python in a file called `tricebot.py`.

Do note empty games are deleted after 30 minutes by this bot.

## Config file
The file (config.conf) should be in this format:

```yaml
username=username
password=yourpassword
serveraddress=ws://server.cockatrice.us:4748
authtoken=nGpzR/KspN6ry7jG8CU4bonN2aujzfJa
certfile=fullchain.pem
certkeyfile=privkey.pem
bindAddr=https://127.0.0.1:8000
clientID=id
roomName=Magic
replayFolder=replays
```
Change the data for what you want. (is whitespace sensitive)
For duplicate property tags, the last line of the tag is used i.e:

The clientID is the client ID of the discord bot attched, use -DDISCORD=0 if you
are not using a discord bot and set the client ID to your IP or random noise. If
discord is set to 1, then the index page of the bot will be an invite link for
that bot (perms are set to admin by default).

```yaml
username=not this
username=this is used

```

### certfile and certkeyfile
Generate some ssl keys and slap them in the folder with the executable and then
change the config file to have the correct names. The api server does not support
CA certificates because it is not web-facing. Ideal configuration would have the
bot running on the same machine as the program that uses it.

# Api docs

### ../api/

\-> Returns the help page.

### ../api/version

\-> Request body should be null -> Returns the server version i.e:

> v1.0

### ../api/checkauthkey

\-> Request body is auth token i.e:

> sampleauthtoken

\-> Returns 1 if the auth token is valid, 0 if not. i.e:

> valid=1

\-> If it is valid or

> valid=0

\-> If it is invalid

### Invalid Auth Tokens

\-> Any of the below requests that have an invalid auth token will give an error with response code 401 and body of

> invalid auth token

### Invalid Commands

\-> Any invalid command will receive a 404 response.

> error 404

### ../api/creategame

#### Creates a game

\-> Request body follows this format (case-sensitive):  

> authtoken=token  
> gamename=name  
> password=password  
> playerCount=2/3/...  
> spectatctorsAllowed=1/0  
> spectatorsNeedPassword=1/0  
> spectatorsCanChat=1/0  
> spectatorsCanSeeHands=1/0  
> onlyRegistered=1/0

**\-> The slot for the bot is automatically made so player count should be the amount of human players.**  
\-> Returns the game id if the game is made; or error if it is not made. i.e:

> gameid=123456 replayName=replay-test-3.cor

if it is made or

> timeout error

if it is not made

### ../api/kickplayer

#### Kicks a player

\-> Request body should be in this format:

> authtoken=token  
> gameid=id returned by creategame  
> target=player name

\-> Response will be success if the bot issued the command.

> success

\-> If the player is not in the game then a response of error not found will be send

> error not found

\-> Due to cockatrice **spaghetti** there is no nice-non-**spaghetti** way for the bot to kick the player and give better output because the CMD ID is ignored by servatrice. Feel free to add this functionality if it is important.

### ../replay-%s-%d.cor

### ../${REPLAY\_FOLDER}/\*\*/\*%s-%d.cor

#### Downloads a replay or shows an error if the replay does not exist.

%d is the game ID as returned by creategame and %s is the game name sent to the api. The replay may be overwritten after enough time. Returns the replay file. If a game name contains one or more slashes then it is stored in a folder within the replay folder and the returned URL from creategame will show where it is stored.
