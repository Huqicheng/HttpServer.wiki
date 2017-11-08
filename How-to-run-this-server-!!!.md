Database(MySQL)
1. create a new database named pm.
2. run the sql file(projectm.sql) in the resource folder of ProjectManagerAPP
 
Http Server(Tomcat)

Clone this repo to your machine, and import an existing project to workspace of Eclipse(J2ee version).

If you haven't installed a J2EE version Eclipse or Tomcat7, or you cannot deploy projects to Tomcat, please ask Yehe for help.

If your version of JRE is 8 instead of 7, you must build the path of this project first. For example, right click this project to "Build Path" -> "Configure Build Path" -> "Libraries", and you will find there exists an error in "JRE System Library", you can remove it first and click "Add Library" to add your own JRE to the library list.

Finally, run the project on Tomcat server.

For the APP, you should set your server IP address as 10.0.0.2 (in the file com.example.huqicheng.config.Config)if you run your sever and your app on the same machine, or you should set your server IP address as the real ip in your Local Area Network.