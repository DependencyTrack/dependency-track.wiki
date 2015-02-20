##Requirements
Dependency-Track is a Java web application that is distributed as a WAR (Java Web Archive). It requires Java Development Kit (JDK) 1.7 or higher and a modern Servlet 3.0 container (Tomcat, Jetty, etc).

##Compiling From Source
`mvn clean package`

##Downloading Binary Distribution
Pre-compiled binaries are available for download at [Bintray](https://bintray.com/stevespringett/owasp/dependency-track/).

##Installation
Copy dtrack.war to your Servlet containers webapps directory. You may have to restart your Servlet container, or manually deploy, if the application doesn't deploy automatically.

Upon starting up for the first time, a dependency-track directory will be created in user.home. This directory contains an embedded H2 database, NIST mirror files, Dependency-Check analysis results and log files. Do not delete, move, or rename this directory.

Additionally, the database will be automatically created and populated with data required for operation. 

##Logging In
Open your web browser and enter the URL to Dependency-Track. For example: http://localhost:8080/dtrack

![Dependency-Track Login Dialog](https://www.owasp.org/images/3/30/Dependency-Track-login-screenshot.png)

The default username and password is: admin/admin. Follow best practices by changing the password upon first login.