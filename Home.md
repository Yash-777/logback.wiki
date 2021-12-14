#### [SLF4J](http://www.slf4j.org/manual.html)

The **Simple Logging Facade for Java (SLF4J)** serves as a simple facade or abstraction for various logging frameworks, such as java.util.logging, logback and log4j. SLF4J allows the end-user to plug in the desired logging framework at deployment time. Note that SLF4J-enabling your library/application implies the addition of only a single mandatory dependency, namely **`slf4j-api-${project.version}.jar`**.

To switch logging frameworks, just replace slf4j bindings on your class path. For example, to switch from java.util.logging to log4j, just replace slf4j-`jdk14-${latest.stable.version}.jar` with `slf4j-log4j12-${latest.stable.version}.jar`.

SLF4J does not rely on any special class loader machinery. In fact, each SLF4J binding is hardwired at compile time to use one and only one specific logging framework.

![](http://www.slf4j.org/images/concrete-bindings.png)

---

#### LOGBACK-CLASSIC
If you wish to use logback-classic as the underlying logging framework, all you need to do is to declare "ch.qos.logback:logback-classic" as a dependency in your pom.xml file as shown below. In addition to `logback-classic-${logback.version}.jar`, this will pull `slf4j-api-${latest.stable.version}.jar` as well as `logback-core-${logback.version}.jar` into your project. Note that explicitly declaring a dependency on `logback-core-${logback.version} or slf4j-api-${latest.stable.version}.jar` is not wrong and may be necessary to impose the correct version of said artifacts by virtue of Maven's "nearest definition" dependency mediation rule.
```xml
<dependency> 
  <groupId>ch.qos.logback</groupId>
  <artifactId>logback-classic</artifactId>
  <version>1.7.30</version>
</dependency>
```

---

