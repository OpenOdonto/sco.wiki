Prerequisites:
* [Setup Database](https://github.com/OpenOdonto/sco/wiki/Setup-Database)
* [Setup Tomcat7](https://github.com/OpenOdonto/sco/wiki/Configure-Application-Server)
* [JAVA 8](https://www.java.com/pt_BR/download/)
* [A WAR file](https://github.com/OpenOdonto/sco/wiki/Building)

Let's assume that:<br/>
_Tomcat 7 path_ : `c:\tomcat7`

To ensure that the application finds the database, we need to configure that.

#### Setup the Database Conncetion
1. Download the example configuration file [HERE](https://github.com/OpenOdonto/sco/raw/master/openodonto-web/src/main/resources/openodonto.properties)
2. Copy the _'openodonto.properties'_ to _c:\tomcat7\conf\openodonto.properties_
3. Edit the configuration file, setting the access info about your MySql Database (like, username and password)

#### Deploy and Run
1. Copy the war file (openodonto.war) to _c:\tomcat7\webapps_
2. Run c:\tomcat7\bin\startup.bat

#### Open Application on Browser
1. Open [http://localhost:8080/openodonto](http://localhost:8080/openodonto) in your browser
2. Login first time with _user:_`admin` and _password:_`admin` (as defined on _Setup Database_ tutorial)

You should see something like:
![start-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0QXJjME9EY0REREU)

[More Features ...](https://github.com/OpenOdonto/sco/wiki/System-Features)