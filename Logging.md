# Internal
Logging inside of Auf REST is implemented on SLF4J API v2.

Most internal logging is done at Debug/Trace level. The application needs to provide an actual logger implementation, e.g., Apache Log4J, to see the logs.

The following is an sample configuration for Log4J 2:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="INFO">
	<Appenders>
		<Console name="console" target="SYSTEM_OUT">
			<PatternLayout
				pattern="%d{HH:mm:ss.SSS} [%-5level] [%X] [%t] %c{1} - %msg%n" />
		</Console>
	</Appenders>
	<Loggers>
		<Logger name="me.ehp246" level="trace" additivity="false">
            <AppenderRef ref="console" />
		</Logger>
		<Root level="info" additivity="false">
			<AppenderRef ref="console" />
		</Root>
	</Loggers>
</Configuration>
```
For Log4j 2 details, please visit [here](https://logging.apache.org/log4j/2.x/manual/index.html).
For SLF4J, visit [here](https://www.slf4j.org/index.html)

# HTTP Logging
See [here](https://github.com/ehp246/auf-rest/wiki/Configuration) for HTTP requests and responses logging.