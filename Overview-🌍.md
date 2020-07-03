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
You can choose which **Color Scheme** use for the match  
```
java -jar SantoriniClient.jar cli dark
java -jar SantoriniClient.jar cli light 
```
❗️Use the ```light``` configuration if you have a terminal with a light color background, such as white <br/><br/>
The default option is dark
```
java -jar SantoriniClient.jar cli
```
## Server Handshake 🦖
The client must register himself to the server, in order to play a match<br/>
This process is called **Handshake** and allows the client to establish a connection with the server<br/>
After a successful handshaking phase the user can choose his nickname and the lobby size for the match<br/>
|Parameter|Example|Description|
|--------|-------|-----------|
|🌍 IP| 127.0.2.1 | Server IP Address |
|🚪 Port| 1337 | Server Port |
|📦 Lobby Size| 2 | Number of the players for the match |
|✏️ Nickname | AstroWLAN | Username for the match |

❗️The server allows just a single copy for each nickname (couldn't exist duplicates). A match will start when a lobby is filled<br/>
‼️ The server may refuses a nickname if it contains strange characters or if it's too long (based on defined regex rules)

## Log Generator 📈
We have built inside the game a **Log Generator System** to keep an eye on the messages shared between the clients and the server. This has helped us to work together on a few bugs even if we were remote and to perform debugging on the code in an easier way, especially on the newtwork 

## Command Line Interface 👾
The Command Line Interface (also known as **CLI**) allows you to play Santorini through your terminal app<br/>
❗️To use Santorini with the Command Line Interface just type ```java -jar SantoriniClient.jar cli``` inside your terminal app<br/><br/>
Here there are a couple of screenshots :<br/><br/>
**Login Sample Screen**<br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Game/CLILoginExample.png" width="40%">
<br/>**Card Selection Sample Screen**<br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Game/CLICardsExample.png" width="40%">
<br/>**Match Sample Screen**<br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Game/CLIBoardExample.png" width="40%">

## Graphic User Interface 📺
The Graphic User Interface (also known as **GUI**) allows you to play Santorini through a colorful and mouse-friendly UI<br/>
❗️To use Santorini with the Graphic User Interface just type ```java -jar SantoriniClient.jar``` inside your terminal app<br/><br/>
Here there are a couple of screenshots :<br/><br/>
**Login Sample Screen**<br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Game/GUILoginExample.png" width="40%">
<br/>**Card Selection Sample Screen**<br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Game/GUICardsExample.png" width="40%">
<br/>**Match Sample Screen**<br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Game/GUIBoardExample.png" width="40%">