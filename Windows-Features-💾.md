🎉 Special thanks to [Gorlenah](https://github.com/Gorlenah) for his work of semplification and improvement of the Windows experience 
# Windows Client 🕹
First of all you have to choose which interface you want to play with
|UI|Requirements|Launch Methods|
|--|------------|-|
|📺 GUI|Requires only the executable|• Console (as it's described in the [overview](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Overview-🌍) section) <br/> • Windows Executable (.exe)|
|👾 CLI|Requires WSL + install a font|• Console (as it's described in the [overview](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Overview-🌍) section) <br/>|

❓ **WSL** is the Windows Subsystem for Linux

### GUI with Windows Executable 
Absolutely the simplest method, it is possible to download two versions of the client, a zip (complete) containing the exe and appropriate java, we will rely on this version (zip-exe), you can simply double click on the exe or if you want to see the error / execution messages on console (apart):<br>

1. Extract the zip in a folder
2. Inside you will find the executable and a jdk folder (do not touch, there is also the [No-JDK](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Game-Client-on-Windows#--how-to-use-the-no-jdk-versions) version)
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

# No-JDK versions ☁️
If you have already installed a version of Java > 1.14 on your system you can skip this point, in the worst case the executable will forward you to the site where you can download the latest jdk version and run the guide at this point<br><br>
You have to download the latest jdk zip package from [Jdk.Java.NET](https://jdk.java.net/) , unzip it, change the folder name to `jdk` (Usually the original name is in the format: `jdk-14.0.1`) and put it in the folder where the client executable is located (identical to the photos above)