Prerequisites:
* [Setup Database](https://github.com/OpenOdonto/sco/wiki/Setup-Database)
* [Setup Tomcat7](https://github.com/OpenOdonto/sco/wiki/Configure-Application-Server)
* [JAVA 8](https://www.java.com/pt_BR/download/)
* [Apache Maven](https://maven.apache.org/download.cgi) (properly configured)

#### Obtain Source Code
1. Clone the 'sco' repository:<br/>
  `git clone https://github.com/OpenOdonto/sco.git`
2. Prepare the source as eclipse project:<br/>
  `mvn eclipse:eclipse`

Whenever changes occur on pom.xml, you must run the command:<br/>
  `mvn clean eclipse:clean eclipse:eclipse install`

#### Configure Eclipse IDE

0. Open [Eclipse EE](https://eclipse.org/downloads/), **choose a different workspace path of git clone path**

1. Check the installation of java 8 (on menu _Window > Preferences_):<br/>
![java8-eclipse-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0YXlKOThtbjl2YlE)

2. Add Tomcat7 runtime (on menu _Window > Preferences > Server > Runtime Enviroment_):<br/>
![add-server-runtime-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0ZXl0dUhIbTlWQUE)

3. Choose _Apache Tomcat v7.0_, check _Create a new local server_:<br/>
![tomcat7-runtime-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0WlZIX2ZPWlJjNlE)

4. Set the tomcat7 path (c:\tomcat7, for instance) (**don't change de name** _Apache Tomcat v7.0_):<br/>
![tomcat7-path-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0SDE2UW5ZTU9LX1k)

#### Configure Java Project

1. On Menu _File > Import..._ choose _General > Existing Projects into Workspace_ to import the project:<br/>
![import-project-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0bHZteDl3NWR1QVU)

2. On _Servers_ tab, right mouse click on _Tomcat v7.0 Server at localhost_ and add project _openodonto-web_:<br/>
![project-to-tomcat-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0bElZaGJCSEp6bG8)

3. Move the project from _'Available'_ to _'Configured'_:<br/>
![activate-project-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0dHptVHhLNWhyQTg)

#### Configure the Database connection

1. Download the example configuration file [HERE](https://github.com/OpenOdonto/sco/raw/master/openodonto-web/src/main/resources/openodonto.properties)

2. Put the configuration file _'openodonto.properties'_ on _'Servers > Tomcat v7.0 Server at localhost-config'_:<br/>
![db-config-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0M1VVWUlLS1ZDbEk)

3. Edit the configuration file, setting the access info about your MySql Database (like, username and password)

#### Running
1. Then, run it, on _Servers_ tab:<br/>
![running-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0bXZ1ZEUwckgwa00)

2. Open [http://localhost:8080/openodonto in your browser](http://localhost:8080/openodonto) in your browser

3. Login first time with _user_:`admin` and _password_:`admin` (as defined on Setup Database tutorial):<br/>
![home-screen](https://drive.google.com/uc?export=view&id=0B-d5JP-RE3s0QXJjME9EY0REREU)
