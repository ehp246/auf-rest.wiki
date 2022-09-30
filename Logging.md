# Internal
Logging inside of Auf REST is implemented on Log4j 2 API.

Most internal logging is done at Debug/Trace level.

The following is an sample configuration:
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

# HTTP Logging
See [Application Configuration](Application-Configuration#http-logging) for HTTP requests and responses logging.