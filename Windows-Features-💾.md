🎉 Special thanks to [Gorlenah](https://github.com/Gorlenah) for his work of semplification and improvement of the Windows experience 
# Windows Client 🕹
First of all you have to choose which interface you want to play with
|UI|Requirements|Launch Methods|
|--|------------|-|
|📺 GUI|Requires only the executable|• Console (as it's described in the [overview](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Overview-🌍) section) <br/> • Windows Executable (.exe)|
|👾 CLI|Requires Windows Subsystem for Linux (WSL) + install a font)|• Console (as it's described in the [overview](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Overview-🌍) section) <br/>|

### GUI with Windows Executable 
Absolutely the simplest method, it is possible to download two versions of the client, a zip (complete) containing the exe and appropriate java, we will rely on this version (zip-exe), you can simply double click on the exe or if you want to see the error / execution messages on console (apart):<br>

1. Extract the zip in a folder
2. Inside you will find the executable and a jdk folder (do not touch, there is also the [No-JDK](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Game-Client-on-Windows#--how-to-use-the-no-jdk-versions) version)
3. Drag the exe, which you find in the folder extracted before, in console (right in the middle of the prompt), you will see the path appear
4. Click on the prompt and hit enter, the client GUI will start
Editing Game Client on Windows

❗️Never touch the extracted folder, you can change its position but not its contents

### CLI Extras
[Stefano](https://github.com/Gorlenah) has written a full guide on his github repo that you can read [here](https://github.com/Gorlenah/StartJavaGameProject-CLI-W10)

## Client Settings ⚙️
### How to use?
This file can be created in the same folder where the executable or the client jar is located

1. Create a new text file called: ```clientSettings.txt``` (Syntax must be identical)
2. For each line of the file enter the desired settings

### Can I write lines to store my data?
Yes, you can insert lines not useful to the program and in any order, remember to keep a correct syntax for the lines containing a setting, we recommend not using this option too much, it can be useful to store various options used previously

### Can I not use it?
Yes, it is optional and you can not use it

### Settings List

**UniqueLogger**
- If true it generates always different log files, If false it generates log files with the same name:
```
uniqueLogger:true
```
or
```
uniqueLogger:false
```
N.B:<br>
- Remember that you can choose only true or false, respect the syntax<br><br>
**DEFAULT: false**

### What happens if I don't respect the syntax?
The default values will be loaded

### Find Examples Here:
[settingsTXT_Examples](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/tree/master/Github%20Resources/settingsTXT)


## Windows Resources 📦
You can find all the Windows resources [here](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/tree/master/Github%20Resources/windows10)

- Complete Client CLI (N.B: Cli does not have a no Jdk version) | Password : groupAM28<br><br>
![completeClientCLI](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/Windows/completeClientCLI.png)

- No-JDK Client GUI | Password : groupAM28 <br><br>
![noJdkClientGUI](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/Windows/noJdkClientGUI.png)

- Complete Client GUI | Password : groupAM28 <br><br>
![completeClientGUI](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/Windows/completeClientGUI.png)

❗️Never touch the extracted folder, you can change its position but not its contents, the contents of the folder must be identical to the photos above, at most it can also contain the server executable

## No-JDK versions ☁️
If you have already installed a version of Java > 1.14 on your system you can skip this point, in the worst case the executable will forward you to the site where you can download the latest jdk version and run the guide at this point<br><br>
You have to download the latest jdk zip package from [Jdk.Java.NET](https://jdk.java.net/) , unzip it, change the folder name to `jdk` (Usually the original name is in the format: `jdk-14.0.1`) and put it in the folder where the client executable is located (identical to the photos above)
# Windows Server 📡