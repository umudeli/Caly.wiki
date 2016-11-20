The Caly project use the following technology 
- Lombok
- Spring Batch
- Spring Integration
- Spring Boot

#1.Configuration of multi-datasource using spring boot (2 datasources created)
@Primary annotation

#2.Assembly

A script bat or sh must launch the caly batch application.
The structure of the application directorylook like this.
 
Caly 
-	Input ( data input folder )
-	Output ( equivalent to log)
-	Log – all   functional/tehnical
-	Lib ( all lib dependencies for our java application ) – May  be not necessary 
-	Bin : all scripts necessary for scheduled jobs ( sql, sh, bat, .. )

--> The plugin ```java maven-assembly-plugin ```  help to create a zip/tar containing the desired structure for deployment

#3.Environment 

Environnment system are often use for various raison. The projet is also configured to use system environment. 
--> set OS env --> SelLocalEnv.bat (Windows)

The application-{profile}.properties use OS env and other variables. 
Profiles are defined in the pom.xml. 

The configuration is done in AppConfiguration.java:

```java
@Configuration
@PropertySource("application-${spring.profiles.active}.properties")
public class AppConfiguration {
```  

#4. Build 
To be build the application for specific environment you have to provide the profile. 
In eclispe cfr image sent

#5. Exo

A unit test has been created to test the EnvelopeProperties. 
Can you create a unit test to test if a placeholder in application.properties is working well ? 

ex :  
```java
app.name=MyApp
app.description=${app.name}
``` 
In the test, you can display the app.description.