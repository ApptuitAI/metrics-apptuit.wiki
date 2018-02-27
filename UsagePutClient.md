The `ApptuitPutClient`, included in JInsight, provides a low-level API to upload metrics to Apptuit from Java.

This approach is recommended only if you already have a framework to collect metrics in your application and are looking for API to report these metrics to Apptuit. For most users, [installing the JInsight Java Agent](UsageJInsightAgent), is a convenient way to access [wide array of metrics](Metrics),  "no coding necessary". If these out-of-box metrics are in-sufficient, it is highly recommended that you use [Dropwizard metrics](http://metrics.dropwizard.io/) to instrument your Java code. JInsight [seamlessly integrates with Dropwizard Metrics](UsageDropwizard), to report the metrics to Apptuit.

The data is compressed with gzip and securely sent over HTTPS by default.

## 1. Include maven dependencies

If you are using Maven/Gradle/Ivy, you can get the dependency definition from
the [JInsight project on Bintray](https://bintray.com/apptuitai/maven/jinsight/_latestVersion)

Alternatively you could download the latest jar from the [Releases Page](https://github.com/ApptuitAI/JInsight/releases)

Sample snippet for a Maven pom.xml:
```xml
<repositories>
  <repository>
    <id>jinsight-bintray</id>
    <url>https://dl.bintray.com/apptuitai/maven</url>
  </repository>
</repositories>
<dependencies>
  <dependency>
    <groupId>ai.apptuit</groupId>
    <artifactId>jinsight</artifactId>
    <version>${jinsight.version}</version>
  </dependency>
```

## 2. Create a client

```java
  private static final ApptuitPutClient putClient = new ApptuitPutClient(APPTUIT_API_KEY, GLOBAL_TAGS_MAP);
```

`APPTUIT_API_KEY` is the Access Token for Apptuit  
`GLOBAL_TAGS_MAP` is a Map of tag value pairs (`Map<String, String>`) that will be applied to all DataPoints. Typically used to add tags like "hostname", "data-center", "environment" etc.

It is highly recommended that you re-use ApptuitPutClient instance to effectively re-use the underlying HTTP connection.

## 3. Upload DataPoints

```java
    Collection<DataPoint> dataPoints = myDataPoints;
    putClient.put(dataPoints);
```
