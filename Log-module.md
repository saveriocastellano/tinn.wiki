
The `Log` module is based on the log4cxx library and therefore loggers can be configured in the same way and support the same functionality brought by log4cxx.  

**Log.init**(_string configPath_)\
Initializes the log module using the provided configuration file. This file must be a valid log4cxx\log4j configuration XML.  
A default configuration can be found in the `conf\` directory of TINN (the default configuration defines a log file under `log/tinn.log`).  
The `OS.init` function must be called one time only in the main thread and then once initialized the library can be used accross all threads (log4cxx is thread safe).  
When initialization fails (configuration file not found or wrong syntax) an exception is thrown.  
The following code shows how to initialize the log module using the default configuration file:
```sh
Log.init("conf/Log4cxxConfig.xml");
```
&nbsp;  
**Log.info**(_string text, [string logger]_)\
Write `text` in the logfile with `INFO` log level.  
If no `logger` name is provided then the default logger (root logger) is used and according to the default configuration the text will be logged to `log/tinn.log`.  
By providing a `logger` name it is possible to log to a different log files other than the default one. This can be done by associating a specific appender to the logger in the configuration file.  
The following configuration XML defines two appenders, one for the root logger logging in `log/tinn.log` and one for a logger called `mylogger` logging in `log/mylogger.log`:
```sh
<?xml version="1.0" encoding="UTF-8" ?>
 <log4j:configuration xmlns:log4j="http://jakarta.apache.org/log4j/">
 <appender name="RollingAppender" class="org.apache.log4j.rolling.RollingFileAppender">
       <param name="File" value="./log/tinn.log" />
       <param name="DatePattern" value="'.'yyyy-MM-dd" />
	<param name="MaxBackupIndex" value="2" />
	<param name="MaxFileSize" value="10GB" />
 	<rollingPolicy class="org.apache.log4j.rolling.TimeBasedRollingPolicy">
		<param name="FileNamePattern" value="./log/tinn.%d{yyyy-MM-dd}.log" />
                <param name="MaxFileSize" value="10GB" />
		<param name="MaxBackupIndex" value="10" />
	</rollingPolicy>
       <layout class="org.apache.log4j.PatternLayout">
          <param name="ConversionPattern" value="[%p] %d %m%n"/>          
       </layout>
  </appender>

  <appender name="RollingAppender" class="org.apache.log4j.rolling.RollingFileAppender">
       <param name="File" value="./log/mylogger.log" />
       <param name="DatePattern" value="'.'yyyy-MM-dd" />
	<param name="MaxBackupIndex" value="2" />
	<param name="MaxFileSize" value="10GB" />
 	<rollingPolicy class="org.apache.log4j.rolling.TimeBasedRollingPolicy">
		<param name="FileNamePattern" value="./log/mylogger.%d{yyyy-MM-dd}.log" />
                <param name="MaxFileSize" value="10GB" />
		<param name="MaxBackupIndex" value="10" />
	</rollingPolicy>
       <layout class="org.apache.log4j.PatternLayout">
          <param name="ConversionPattern" value="[%p] %d %m%n"/>          
       </layout>
  </appender>
 
  <mylogger>
        <priority value="all" />
        <appender-ref ref="RollingAppenderMyLogger"/>
  </mylogger>

  
  <root>
        <priority value="all" />
        <appender-ref ref="RollingAppender"/>
  </root>
 </log4j:configuration>
```
```sh
Log.init("examples/Log4cxxConfig_two_logfiles.xml");
Log.info("this will be logged to mylogger.log", "mylogger");
Log.info("this will be logged to tinn.log");
```
&nbsp;  
&nbsp;
info