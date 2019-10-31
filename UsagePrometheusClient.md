The `PrometheusClient`, included in metrics-apptuit-prometheus-client, provides Java API to query metrics from Apptuit using [Prometheus Query language](https://prometheus.io/docs/prometheus/latest/querying/basics/).

## 1. Include maven dependencies

If you are using Maven/Gradle/Ivy, you can get the dependency definition from
the [metrics-apptuit project on Bintray](https://bintray.com/apptuitai/maven/metrics-apptuit/_latestVersion)

Sample snippet for a Maven pom.xml:
```xml
<repositories>
  <repository>
    <id>apptuitai-bintray</id>
    <url>https://dl.bintray.com/apptuitai/maven</url>
  </repository>
</repositories>
<dependencies>
  <dependency>
    <groupId>ai.apptuit.metrics</groupId>
    <artifactId>metrics-apptuit-prometheus-client</artifactId>
    <version>${metrics.apptuit.version}</version>
  </dependency>
```

## 2. Create a client

```java
  private static final PrometheusClient client = new PrometheusClient(APPTUIT_API_KEY);
```

`APPTUIT_API_KEY` is the Access Token for Apptuit  

It is highly recommended that you re-use `PrometheusClient` instance to effectively re-use the underlying HTTP connection.

## 3. Execute Query

```java
    QueryResponse response = client.query(System.currentTimeMillis()-300000, System.currentTimeMillis(), "node_cpu_used_percent{env='prd'}";
    if (response.getStatus() == AbstractResponse.STATUS.error) {
      System.err.println("ERROR [" + response.getErrorType() + "]: " + response.getError());
    } else {
      List<String> warnings = response.getWarnings();
      if (warnings.size() > 0) {
        System.err.println("WARNINGS: " + warnings);
      }
      for (TimeSeries series : ((MatrixResult) response.getResult()).getSeries()) {
        System.out.println("Series: " + series.getLabels());
        for (TimeSeries.Tuple dataPoint : series.getValues()) {
          System.out.println(dataPoint.getTimestamp() + ":" + dataPoint.getValue());
        }
      }
    }
```
