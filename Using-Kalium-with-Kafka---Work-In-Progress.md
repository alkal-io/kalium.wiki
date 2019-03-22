## Instantiating Kalium
The first thing you need to do is to instantiate a Kalium instance. You should probably use only one instance of Kalium per JVM runtime. Using multiple instances is possible and recommended in cases where there more than on queue clusters to interact with.

Instantiate Kalium using the a ```Kalium.Builder```:

``` java
    Kalium kalium = Kalium.Builder()
        .setQueue(new KaliumKafkaQueueAdapter("localhost:9092"))
        .build();
```

## Defining a reaction

At this point, a Kalium instance was configured to use a ```KaliumKafkaQueueAdapter``` that connect to a Kafka broker running on ```localhost:9092```

To start using Kalium you need to define a **reaction** method to an Object Type. Currently, an Object's class is used to define the object type.

Kalium provides two ways to define a reaction

### Using a reactor class
A reactor class is a class with methods that are annotated with ```@On``` annotation. For example, the following reactor class has two methods that are annotated with ```@On```

``` java
public class PaymentProcessor {
    private Kalium kalium;

    public PaymentProcessor(Kalium kalium) {
        this.kalium = kalium;
    }

    @On("payment.processed == false")
    public void processPayment(Payment payment) {
        // Do something with the payment, e.g. call Stripe to make the actual payment
        payment.processed = true;
        kalium.post(payment);
    }

    @On("payment)
    public void archivePayment(Payment payment) {
        // store the payment somewhere
    }
}
```

Add the reactor to kalium and start reacting to ```Process``` objects using the following lines:
``` java
    ...
    kalium.addReactor(new PaymentProcessor(kalium));
    kalium.start()
...
```

By adding a reactor to a kalium instance your app can start reacting to objects that are posted to Kalium. By design, each object will be processed by only one instance of a reactor class. For instance, if you're trying to create a scalable Payment Processing service, using the logic provided in the example above, you can launch multiple instances of Kalium that uses the same reactor class, ```PaymentProcessor```. In such setup, a posted object of type ```Payment``` will be processed by only one Kalium instance.
This is achieved by leveraging Kafka's Consumer Group concept under the hood.

