## Bundled JAR 🧱
We have already bundeled all you need to play the game inside the **DELIVERABLES** folder<br/>
Inside this folder there is a sub-directory called **JAR** which contains the ```SantoriniClient.jar``` and the ```SantoriniServer.jar```<br/><br/>
❗️ We have decided to keep the client separated from the server just for a matter of order and functionalty<br/>
Our server is "transparent" to the client. This means that one day in the future you will be able to create, for example, an iOS version of the game in Swift and you will be able to keep using the old server written in JAVA without any change to him<br/>

## Maven 🦉
If you want to build again the packages you have just to go inside the Maven tab in IntelliJ and run the command ```package```<br/>
You'll find the two new shiny JAR in the folder **TARGET** inside the project<br/><br/>
❗️ This also performs all the **tests** that we have written for the game <br/>

## Tests 🔦
If you want to perform the tests that we have written with **JUnit** simply right-click on the sub-directory ```java``` inside the ```test``` folder and choose ```Run All Tests```