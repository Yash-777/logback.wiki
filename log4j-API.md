
> GitHub Repositories: [commons-logging](https://github.com/apache/commons-logging), [log4j](https://github.com/apache/log4j), [log4j 2](https://github.com/apache/logging-log4j2)

Apache Log4j 2 is an upgrade to Log4j that provides significant improvements over its predecessor, Log4j 1.x, and provides many of the improvements available in Logback while fixing some inherent problems in Logback's architecture.

---

> Restrict LDAP access via JNDI [#608](https://github.com/apache/logging-log4j2/pull/608). Remote Code Execution vulnerability `CVE-2021-44228` was found in Apache Log4j library. RCE impacts Log4j 2 version of 2.0 to 2.14.1. By upgrading it to 2.15.0 will resolve the issue.



**CVE-2021-44228**<br/>
The Log4j team has been made aware of a security vulnerability, CVE-2021-44228, that has been addressed in Log4j 2.15.0.

 * As of Log4j 2.15.0 this feature is now disabled by default.
 * Log4j 2.16.0 - Disabling JNDI functionality by default and Removing Message Lookups.

---

![](https://logging.apache.org/log4j/2.x/images/ls-logo.jpg)

 * [2.x Appenders](https://logging.apache.org/log4j/2.x/manual/appenders.html)
 * [`Configuration.html#PropertySubstitution`](http://logging.apache.org/log4j/2.x/manual/configuration.html#PropertySubstitution)


```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="trace" name="ProjectName" packages="">
  <Properties>
    <Property name="fileName">${sys:catalina.home}/logs/${name}-${environment}.log</Property>
    <Property name="filePattern">${sys:catalina.home}/logs/archive/$${date:yyyy-MM}/${name}-${environment}-%d{MM-dd-yyyy}-%i.log.gz</Property>
    <Property name="mailerror.host">yash777@github.com</Property>
  </Properties>
    <Appenders>
        <RollingRandomAccessFile name="RollFile" fileName="${fileName}" filePattern="${filePattern}">
            <PatternLayout>
                <Pattern>%d %-5p (%F:%L) - %m%n</Pattern>
            </PatternLayout>
            <Policies>
                <TimeBasedTriggeringPolicy />
                <SizeBasedTriggeringPolicy size="10 MB"/>
            </Policies>
            <DefaultRolloverStrategy max="20"/>
        </RollingRandomAccessFile>

        <SMTP name="MailError" subject="${env.mail.subject}" to="${mailerror.to}" from="${mailerror.from}"
          smtpHost="${mailerror.host}" smtpPort="25" bufferSize="50" >
            <ThresholdFilter level="ERROR" onMatch="ACCEPT" onMismatch="DENY"/>
            <PatternLayout>
                <pattern>%d %-5p (%F:%L) - %m%n</pattern>
            </PatternLayout>
        </SMTP>
    </Appenders>
    <Loggers>
        <Root level="trace">
            <AppenderRef ref="RollFile"/>
            <AppenderRef ref="MailError" level="ERROR"/>
        </Root>
    </Loggers>
</Configuration>
```
Remaining properties like `env.mail.subject`, `mailerror.to`, ... are collected from the `POM.xml` properties. Pom xml to use 2.X version dependencies.

```xml
<profiles>
    <profile>
        <id>dev</id>
        <activation> <activeByDefault>true</activeByDefault> </activation>
        <properties>
            <war.classifier>dev</war.classifier>
            <environment>DEV</environment>
            <mailerror.to>username1@domain.com,username2@domain.com</mailerror.to>
            <mailerror.from>username@domain.com</mailerror.from>
            <env.mail.subject>...</env.mail.subject>
        </properties>
    </profile>
    <profile>
        <id>int</id>
        <properties>
            <war.classifier>int</war.classifier>
            <environment>INT</environment>
            <mailerror.to>username1@domain.com,username2@domain.com</mailerror.to>
            <env.mail.subject>...</env.mail.subject>
        </properties>
    </profile>
</profiles>

<properties>
    <log4j-version>2.11.0</log4j-version>
    <slf4j-log4j12-version>1.8.0-beta2</slf4j-log4j12-version>
    <commons-logging>1.2</commons-logging>
</properties>
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
    <version>${log4j-version}</version>
</dependency>
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>${log4j-version}</version>
</dependency>
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-web</artifactId>
    <version>${log4j-version}</version>
</dependency>

<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-slf4j-impl</artifactId>
    <version>${log4j-version}</version>
</dependency>

<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>1.7.25</version>
</dependency>

<!-- For having the Tomcat Connection Pool logs in our log files START -->
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-jul</artifactId>
    <version>${log4j-version}</version>
</dependency>
<!-- For having the Tomcat Connection Pool logs in our log files END -->

<dependency>
    <groupId>commons-logging</groupId>
    <artifactId>commons-logging</artifactId>
    <version>${commons-logging}</version>
</dependency>
```

