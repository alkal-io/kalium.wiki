# Adding Kalium to your project

## Prerequisites 
Currently, Kalium has only an Apache Kafka implementation. To start using Kalium, you'll have to set up an Apache Kafka cluster. Follow the instructions [here](https://kafka.apache.org/quickstart) to install Kafka.

Once Kafka is installed you can connect Kalium to it using a Kalium-Kafka library.

## Adding Kalium-Kafka library to your project

Kalium's Maven group ID is `io.alkal` and its artifact ID is `kalium-kafka`.
To add a dependency on On using Maven, use the following:

```xml
<dependency>
  <groupId>io.alkal</groupId>
  <artifactId>kalium-kafka</artifactId>
  <version>0.0.1</version>
</dependency>
```

To add a dependency using Gradle:

```gradle
dependencies {
  compile 'io.alkal:kalium-kafka:0.0.1'
}
```