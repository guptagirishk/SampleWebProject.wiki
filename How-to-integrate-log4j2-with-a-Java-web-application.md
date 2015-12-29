### Get the required jar files
For a simple Java web application you would need following two jar files:
* log4j-api-2.5.jar 
* log4j-core-2.5.jar

I have used log4j2 version 2.5 which is latest available at this date. The files can be downloaded from Apache site http://logging.apache.org/log4j/2.x/download.html. Once you unzip the downloaded file it would contain many more jars but they would be required for specific cases. For a simple java web application the above two would suffice. If you are using Maven, add the required artifacts. 

### Add the jars to your project
If you are using Eclipse put the jar files in <root>/WEB-INF/lib directory or add the jars in project's classpath.

### log4j2 configuration
log4j2 needs to be configured. You can either use a configuration file or define runtime configuration. We will use a configuration file here. The file should be named as log4j2.xml and should be kept in <root>WEB-INF/classes directory. Following is a sample log4j2.xml file:
```
<?xml version="1.0" encoding="UTF-8"?>
<configuration status="WARN">
  <appenders>
    <Console name="Console" target="SYSTEM_OUT">
      <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
    </Console>

    <File name="MyFile" fileName="/logs/app.log">
        <PatternLayout pattern="%d{yyyy-mm-dd HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
    </File>             
  </appenders>

  <loggers>     
    <root level="debug">
      <appender-ref ref="Console" level="info"/>
       <appender-ref ref="MyFile" level="info"/>
    </root>    
  </loggers>
</configuration>  
```
Notice the fileName which refers to the file in which logs would be written. Make sure that required permissions are given for this file.

### Configuration in web.xml (not mandatory, but can be useful)
Add the following in web.xml file
```
<context-param>
        <param-name>log4jConfiguration</param-name>
        <param-value>/WEB-INF/classes/log4j2.xml</param-value>
    </context-param>
```
### Use the logger class
Now you should be able to use log4j2. 
Import the following in your class
```
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
```
Get instance of logger
```
private static final Logger logger = LogManager.getLogger("YOUR_CLASS_NAME");
```
And use different methods based on situation:
```
logger.info("Entered in doGet method");
logger.error("Could not close db connection.");
```

That's it. Thanks for reading. Suggestions are most welcome!

