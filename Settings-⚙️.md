# Server Settings 📡
## How to use? 🤔
This file can be created in the same folder where the executable or the server jar is located

1. Create a new text file called: ```serverSettings.txt``` (Syntax must be identical)
2. For each line of the file enter the desired settings

### Can I write lines to store my data? 
Yes, you can insert lines not useful to the program and in any order, remember to keep a correct syntax for the lines containing a setting, we recommend not using this option too much, it can be useful to store various options used previously

### Can I not use it? 
Yes, it is optional and you can not use it

## Settings List ⚙️
Here there are all the available settings<br/>

**Server Port**
Set a different port for the server:
```
serverPort:4000
```
❗️You can choose a port between 1024 and 65535 inclusive, respect the syntax [**DEFAULT: 1337**]<br>
***
**MaxNumLobbies**</br>
Set the maximum number of ACTIVE lobbies that the server will manage:
```
maxNumLobbies:1
```
❗️You can choose a number between 1 and 999 inclusive, respect the syntax [**DEFAULT: 5**]<br>
⚠️ Lobbies are considered active when the game is started<br>
***
**DebugMessages**<br/>
If true enable debug messages on the cli, If false they are not enabled:
```
debugMessages:true or debugMessages:false
```
❗️You can choose only true or false, respect the syntax [**DEFAULT: false**]<br>

### What happens if I don't respect the syntax?
The default values will be loaded

## Examples
💾 [settingsTXT_Examples](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/tree/master/Github%20Resources/settingsTXT)<br/>

Here there are a couple of screenshots :<br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Windows%20Extra/serverSettingsExample.png" width="20%">

<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Windows%20Extra/serverSettingsResults.png" width="30%">


# Client Settings 👾
## How to use? 🤔
This file can be created in the same folder where the executable or the client jar is located

1. Create a new text file called: ```clientSettings.txt``` (Syntax must be identical)
2. For each line of the file enter the desired settings

### Can I write lines to store my data?
Yes, you can insert lines not useful to the program and in any order, remember to keep a correct syntax for the lines containing a setting, we recommend not using this option too much, it can be useful to store various options used previously

### Can I not use it?
Yes, it is optional and you can not use it

## Settings List ⚙️
**UniqueLogger**<br>
If true it generates always different log files, If false it generates log files with the same name:
```
uniqueLogger:true or uniqueLogger:false
```
❗️You can choose only true or false, respect the syntax [**DEFAULT: false**]<br>

### What happens if I don't respect the syntax?
The default values will be loaded

## Examples
💾[settingsTXT_Examples](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/tree/master/Github%20Resources/settingsTXT)