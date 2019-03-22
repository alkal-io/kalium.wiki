# Adding Kalium to your project

## Prerequisites 
Currently, Kalium has only an Apache Kafka implementation. To start using Kalium, you'll have to set up an Apache Kafka cluster. Follow the instructions [here](https://kafka.apache.org/quickstart) to install Kafka.

Once Kafka is installed you can connect Kalium to it using a Kalium-Kafka library.

## Adding Kalium-Kafka library to your project

Kalium can be downloaded from Maven Central. Check this [link](https://mvnrepository.com/artifact/io.alkal/kalium-kafka) to find latest version.

For Maven, add the following ```<dependency>``` in your pom.xml:

```xml
<dependency>
  <groupId>io.alkal</groupId>
  <artifactId>kalium-kafka</artifactId>
  <version>0.0.1</version>
</dependency>
```

For Gradle, add the following dependency to your build.gradle:

```gradle
dependencies {
  compile 'io.alkal:kalium-kafka:0.0.1'
}
```