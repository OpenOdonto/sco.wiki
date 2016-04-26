The final product of this project is a WAR (**W**eb application **AR**chive).<br/>
On common Java environment, the war file is the deployable artefact for an Application Server (JSP/Servlet Container).<br/>
So, you need an war file to run.<br/>

You can also download a ready war file [HERE](https://github.com/OpenOdonto/sco/releases).

Or do it yourself, from source code.<br/>
This project use [Apache Maven<sup>TM<sup>](https://maven.apache.org/) to building.

Prerequisites:
* Apache Maven (properly configured)

Let's build:

* Clone the 'sco' repository<br/>
  `git clone https://github.com/OpenOdonto/sco.git`

* On sco root path, run:<br>
  `mvn clean install`

* The WAR file must have been made in path:<br/>
  `/sco/openodonto-web/target/openodonto.war`

The next step should be [to configure](https://github.com/OpenOdonto/sco/wiki/Configure-Application-Server) the application server.