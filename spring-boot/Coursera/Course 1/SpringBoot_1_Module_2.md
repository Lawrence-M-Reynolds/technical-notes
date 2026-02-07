# Compared to previous spring
- Actuator
- Embedded Server
- Logging and error handling
- Profiles and configuration properties.

## Autoconfigure annotations
can be used to detect on class presents in the classpath, config params etc
This is how autoconfiguration of components/modules is set up.

## Spring boot dev tools
Allows hod-deploy after changes.
    Includes: Java, properties, views
    Excludes changes to pom

## Profiles
src/main/resources/application.properties can specify config such as:

````
logging.level.org.springframework=debug
````

Say you have environments dev/test/prod

you can create another copy of the properties file with the relevant name:

src/main/resources/application.properties-dev

Now, on each environment the default properties file can specify which other properties file to include.
So on dev, the **application.properties** may have:

````
spring.profiles.active=dev
````

It will now merge the properties with those in **application.properties-dev**, with those in the dev file taking prioity.

## @ConfigurationProperties
Allows specific classes to be autopopulated with properties based by a previx and name.

## Actuator
Enables monitoring of the application.

Provides endpoints:
- list of all beans
- application health info.
- metris
- request mappintgs of servlets
- ..

you can get to the root of the rest end-point:

localhost:8080/actuator

You can enable all features via pproperties:
management.endpoints.web.explosure.include=*

see: 
- configprops   -> configuration properties set.
- beans         -> spring beans in the application
- env           -> details about the envronment
- metrics       -> You can view a list of metrics, using anyone as the next component of the url will drill down.
