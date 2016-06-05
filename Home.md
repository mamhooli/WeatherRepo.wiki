Welcome to WeatherApp!!!

This web application has been designed for getting the real-time weather updates for Sydney, Melbourne, and Wollongong. More cities can be added at a later stage, depending on the requirements.

The front end of this application is developed using bootstrap, javascript libraries and Spring MVC architecture.

Prerequisites:
•	To deploy directly using Maven into Tomcat server we have to make sure that Tomcat settings are configured to enable admin privilege and Maven settings configured with Tomcat server.
•	Fetch tomcat-users.xml under TOMCAT_HOME/conf and enable admin role by adding following line
<role rolename="manager"/>
•	Add or update user details to allow admin access.
<user username="tomcat" password="<must-be-changed>" roles="tomcat,admin,manager"/>
•	Fetch settings.xml from MAVEN_HOME/conf and make sure Tomcat server is configured.
    <server>
     <id>tomcat</id>
     <username>tomcat</username>
     <password>tomcat</password>
    </server>

Note that above settings are indicative and please check if your settings are already enabled to allow deployments via Maven.

   Deployment: 
•	Run the following command from the root of the project i.e where pom.xml is present.
             mvn clean tomcat:run-war

•	The above command shall compile, package, validate and deploy the war file to Tomcat server and    it is started at: http://localhost:<tomcat port>/weatherService/

    Validation:
•	Three Junit test cases have been embedded in the code and they will be run before deploying the application to Tomcat. This will give us information front hand if there is any issue with the dervice.
