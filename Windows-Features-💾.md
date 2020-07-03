🎉 Special thanks to [Gorlenah](https://github.com/Gorlenah) for his work of semplification and improvement of the Windows experience 
# Windows Client 🕹
First of all you have to choose which kind of interface you want to play with
|UI|Requirements|Launch Methods|
|--|------------|-|
|📺 GUI|Requires only the executable|• Console (as it's described in the [overview](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Overview-🌍) section) <br/> • Windows Executable (.exe)|
|👾 CLI|Requires WSL + install a font|• Console (as it's described in the [overview](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Overview-🌍) section) <br/>|

❓ **WSL** is the Windows Subsystem for Linux

### GUI with Windows Executable 
Absolutely the simplest method, it is possible to download two versions of the client, a zip (complete) containing the exe and appropriate java, we will rely on this version (zip-exe), you can simply double click on the exe or if you want to see the error / execution messages on console (apart):<br>

1. Extract the zip in a folder
2. Inside you will find the executable and a jdk folder (do not touch, there is also the [No-JDK](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Windows-Features-%F0%9F%92%BE#no-jdk-versions-%EF%B8%8F) version)
3. Drag the exe, which you find in the folder extracted before, in console (right in the middle of the prompt), you will see the path appear
4. Click on the prompt and hit enter, the client GUI will start
Editing Game Client on Windows

❗️Never touch the extracted folder, you can change its position but not its contents

### CLI Extras
[Stefano](https://github.com/Gorlenah) has written a full guide on his github that you can read [here](https://github.com/Gorlenah/StartJavaGameProject-CLI-W10)

## Windows Resources 📦
You can find all the Windows resources [here](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/tree/master/Github%20Resources/windows10)

 • Complete Client CLI (N.B: Cli does not have a no Jdk version) | Password : groupAM28 <br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Windows%20Extra/completeClientCLI.png" width="20%">

 • No-JDK Client GUI | Password : groupAM28 <br/> 
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Windows%20Extra/noJdkClientGUI.png" width="20%">


 • Complete Client GUI | Password : groupAM28 <br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Windows%20Extra/completeClientGUI.png" width="20%">

❗️Never touch the extracted folder, you can change its position but not its contents, the contents of the folder must be identical to the photos above, at most it can also contain the server executable

# Windows Server 📡
First of all you have to choose a launch method to use the server
|UI|Launch Methods|
|--|-|
|👾 CLI|• Console with ```java -jar server-name.jar``` <br/> • Windows Executable (recommended Windows terminal) <br/> • Launcher (requires Windows terminal)  |

❗️In all 3 cases it is recommended to use Windows Terminal to display the colors in the terminal and in this way to better follow its execution

💾 Download [Windows-Terminal](https://www.microsoft.com/it-it/p/windows-terminal/9n0dx20hk701) | [MS-Store](https://www.microsoft.com/store/productId/9N0DX20HK701) | Look for it on the windows store if the link doesn't work

### Methods Analysis
Surely the simplest methods are 2 and 3, because they only require the installation of windows terminals, point 2 is by far the most intuitive<br><br>
Remember there are multiple versions of the server, some of which have included java, the guide does not refer to the installation of java, therefore the full version is recommended, or you can download the lighter NO-JDK versions and insert the dependencies yourself as explained [here](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Windows-Features-%F0%9F%92%BE#no-jdk-versions-%EF%B8%8F)

***

**First Method: JAVA**<br/>
This point will not be treated as it requires a lot of knowledge such as: installing java, setting system paths or alternatively starting from jdk/bin, it is recommended only for expert users `Minimum Java version required 1.14`

***

**Second Method: WINDOWS EXE**<br/>
Absolutely the simplest method, it is possible to download two versions of the server, a zip (complete) containing the exe and appropriate java, we will rely on this version:<br>

1. Extract the zip in a folder
2. Inside you will find the executable and a jdk folder (do not touch)
3. Download [Windows-Terminal](https://www.microsoft.com/store/productId/9N0DX20HK701) if the link does not work download from the microsoft store and wait for it to be installed
4. Start windows terminal, you should find the command prompt as first tab
5. Drag the exe, which you find in the folder extracted before, in windows terminal (right in the middle of the prompt), you will see the path appear
6. Click on the prompt and hit enter, the server will start

❗️Never touch the extracted folder, you can change its position but not its contents

***
**Third Method: WINDOWS LAUNCHER**<br/>
Follow the second method up to step 3, then:

1. Download the launcher.bat for the server, or you can create it yourself with a text file
```
start wt -p "Prompt dei comandi" cmd /c C:\Users\ProgettoFinale-IDS\Desktop\SantoriniServer\SantoriniServerAM28.exe
```
2. Now you just have to modify the launcher with a text editor according to your configuration<br>
a) `"Prompt dei comandi"` : indicates the profile of windows terminal on which the program will be launched, visible in `WS-Terminal> settings> profiles> name`<br>if you do not change it, the default console will be used, even if it is incorrect<br>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Windows%20Extra/wsTerminalCmdJson.png" width="40%"><br>
b) `C:\Users\ProgettoFinale-IDS\Desktop\SantoriniServer\SantoriniServerAM28.exe` : Indicates the path to the extracted exe, just replace that line with the path of your extracted exe<br><br>
c) Done this save the changes and from now on you can comfortably start the server through this launcher, if it doesn't work, check that you have installed windows terminal and that the launcher has been set correctly<br><br>
d) We recommend leaving everything in the server folder and creating a link to the launcher<br><br>

- [Video Guide](https://vimeo.com/424310588) | Password : `groupAM28-VideoGuides`

***

## Windows Resources 📦
You can find all the Windows resources [here](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/tree/master/Github%20Resources/windows10)

 • Complete Server | Password : groupAM28 <br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Windows%20Extra/completeServer.png" width="20%">

 • No-JDK Server | Password : groupAM28 <br/>
<img src="https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/Screenshots/Windows%20Extra/noJdkServer.png" width="20%">


❗️Never touch the extracted folder, you can change its position but not its contents, the contents of the folder must be identical to the photos above, at most it can also contain the client executable


# No-JDK versions ☁️
If you have already installed a version of Java > 1.14 on your system you can skip this point, in the worst case the executable will forward you to the site where you can download the latest jdk version and run the guide at this point<br><br>
You have to download the latest jdk zip package from [Jdk.Java.NET](https://jdk.java.net/) , unzip it, change the folder name to `jdk` (Usually the original name is in the format: `jdk-14.0.1`) and put it in the folder where the executable is located 