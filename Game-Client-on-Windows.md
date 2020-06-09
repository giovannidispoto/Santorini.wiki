# Choose which interface you want to play with
- GUI (requires only the executable)<br>

![windowsGUI](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/Windows/windowsGUI.png)
- CLI (requires Windows Subsystem for Linux (WSL) + install a font)<br>

![windowsCLI](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/Windows/windowsCLI.png)

## - GUI:
### What ways?

1. Start it as a jar in your favorite console: ```java -jar client-name.jar```
2. Start it from Windows executable (double click or start the exe from console)

***

### Second Method: WINDOWS EXE
Absolutely the simplest method, it is possible to download two versions of the client, a zip (complete) containing the exe and appropriate java, we will rely on this version (zip-exe), you can simply double click on the exe or if you want to see the error / execution messages on console (apart):<br>

1. Extract the zip in a folder
2. Inside you will find the executable and a jdk folder (do not touch, there is also the [No-JDK](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/wiki/Game-Client-on-Windows#--how-to-use-the-no-jdk-versions) version)
3. Drag the exe, which you find in the folder extracted before, in console (right in the middle of the prompt), you will see the path appear
6. Click on the prompt and hit enter, the client GUI will start

### - WARNING!!
Never touch the extracted folder, you can change its position but not its contents

***

## - CLI:
### What ways?

1. Start it as a jar in your WSL console: ```java -jar client-name.jar cli```

- Complete Guide (with also link to tutor guide): [LINK](https://github.com/Gorlenah/StartJavaGameProject-CLI-W10)


***
## Find Windows Files at GitHub Resources [W10-GitRoot](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/tree/master/Github%20Resources/windows10)

- Complete Client CLI (N.B: Cli does not have a no Jdk version) | Password : groupAM28<br><br>
![completeClientCLI](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/Windows/completeClientCLI.png)

- No-JDK Client GUI | Password : groupAM28 <br><br>
![noJdkClientGUI](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/Windows/noJdkClientGUI.png)

- Complete Client GUI | Password : groupAM28 <br><br>
![completeClientGUI](https://github.com/giovannidispoto/ing-sw-2020-Crippa-Dispoto-Facchinetti/blob/master/Github%20Resources/WikiResources/Windows/completeClientGUI.png)

<br>
!! WARNING !!
<br>
Never touch the extracted folder, you can change its position but not its contents, the contents of the folder must be identical to the photos above, at most it can also contain the server executable

### - How to use the No-JDK versions
If you have already installed a version of Java > 1.14 on your system you can skip this point, in the worst case the executable will forward you to the site where you can download the latest jdk version and run the guide at this point<br><br>
You have to download the latest jdk zip package from [Jdk.Java.NET](https://jdk.java.net/) , unzip it, change the folder name to `jdk` (Usually the original name is in the format: `jdk-14.0.1`) and put it in the folder where the client executable is located (identical to the photos above)

***
