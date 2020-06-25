## Play a Match 🎮
To play a Santorini match you have to follow two simple steps inside your terminal:
1. Launch the server 
2. Launch the client, choosing the graphic mode that you prefer <br/>

|Function|Command|Description|
|--------|-------|-----------|
|📡 Server |java -jar SantoriniServer.jar|Launch the server|
|👾 CLI |java -jar SantoriniClient.jar cli|Use the game with the CLI mode|
|📺 GUI|java -jar SantoriniClient.jar| Use the game with the GUI mode |

## Dark Mode 🦇
You can choose which color scheme use for the match  
```
java -jar SantoriniClient.jar cli dark
java -jar SantoriniClient.jar cli light
```
The default one is dark
```
java -jar SantoriniClient.jar cli
```
## Client Setup ⚙️
An overview about the client parameters requested to establish a connection with the server <br/>
|Parameter|Example|Description|
|--------|-------|-----------|
|⛩ Port| 1337 | Server Port |
|🌍 IP| 127.0.2.1 | Server IP Address |
|📦 Lobby Size| 2 | Number of the players allowed in the lobby |
|✏️ Nickname | DarkAngel97 | Your username for the match |

## Log Generator 📈
We have built inside the game a Log Generator system to keep an eye on the messages shared between the clients and the server. This has helped us to work together on a few bugs even if we were remote