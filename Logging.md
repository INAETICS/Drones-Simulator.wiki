We integrated pax-logging to allow for a scala of logging API's and to aggregate all logging before pushing it out to a destination. To allow logging for your bundle:

- Include the pax-logging-api and pax-logging-service bundles in your felix deployment
- Add pax-logging-api as a dependency to your pom.xml (already included in dependencymanagement in top parent pom): 
```
<dependency>
    <groupId>org.ops4j.pax.logging</groupId>
    <artifactId>pax-logging-api</artifactId>
</dependency>
```

- Now use ```import org.apache.log4j.Logger;``` and ```Logger.getLogger("<some logger grouping name>").{debug,fatal,info,warning,error,trace}("<some message>")``` to log your messages.