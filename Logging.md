Logging inside of AufREST is implemented on Log4j 2 API. Log4j-api module is required by the framework at runtime. But it does not require the log4j2-core module. The application can choose its own preferred implementation.

Most logging is done at Debug level while HTTP requests and responses are logged at Trace level.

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

Before making a HTTP call, the framework sets `x-aufrest-request-id` to `org.apache.logging.log4j.ThreadContext`. It also sets it as a header for the request. The name and value are removed from the context once the response is processed.

For Log4j 2 details, please visit [here](https://logging.apache.org/log4j/2.x/manual/index.html).
