## How to use?
This file can be created in the same folder where the executable or the server jar is located

1. Create a new text file called: ```serverSettings.txt``` (Syntax must be identical)
2. For each line of the file enter the desired settings

### Can I write lines to store my data?
Yes, you can insert lines not useful to the program and in any order, remember to keep a correct syntax for the lines containing a setting, we recommend not using this option too much, it can be useful to store various options used previously

### Can I not use it?
Yes, it is optional and you can not use it

## Settings List
One line for each setting (The order is not important)<br>
1. [ServerPort](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Server-Options-with-serverSettings.txt#1-serverport)
2. [MaxNumLobbies](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Server-Options-with-serverSettings.txt/#2-maxnumlobbies)
3. [DebugMessages](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Server-Options-with-serverSettings.txt/#3-debugmessages)
***
### 1) ServerPort
***
- Set a different port for the server:
```
serverPort:4000
```
N.B:<br>
- Remember that you can choose a port between 1024 and 65535 inclusive, respect the syntax<br><br>
**DEFAULT: 1337**
***

### 2) MaxNumLobbies
***
- Set the maximum number of ACTIVE lobbies that the server will manage:
```
maxNumLobbies:1
```
N.B:<br>
- Remember that you can choose a number between 1 and 999 inclusive, respect the syntax<br>
- Lobbies are considered active when the game is started<br><br>
**DEFAULT: 5**
***
### 3) DebugMessages
***
- If true enable debug messages on the cli, If false they are not enabled:
```
debugMessages:true
```
or
```
debugMessages:false
```
N.B:<br>
- Remember that you can choose only true or false, respect the syntax<br><br>
**DEFAULT: false**
***

## What happens if I don't respect the syntax?
The default values will be loaded

## Find Examples Here:
[settingsTXT_Examples](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/tree/master/Github%20Resources/settingsTXT)

![serverSettingsExample](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/serverSettingsExample.png) ![serverSettingsResults](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/serverSettingsResults.png)