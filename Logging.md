Logging inside of AufREST is implemented on Log4j 2 API. Log4j-api module is required by the framework at runtime. But it does not require the log4j2-core module. The application can choose its own preferred implementation.

Most logging is done at Debug level. However HTTP request/response including body is logged at Trace level.

For Log4j 2 details, please visit [here](https://logging.apache.org/log4j/2.x/manual/index.html).
