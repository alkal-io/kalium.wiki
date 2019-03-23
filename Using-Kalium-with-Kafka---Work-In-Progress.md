## Instantiating Kalium
The first thing you need to do is to instantiate a Kalium instance. You should probably use only one instance of Kalium per JVM runtime. Using multiple instances is possible and recommended in cases where there more than on queue clusters to interact with.

Instantiate Kalium using the a ```Kalium.Builder```:

``` java
    Kalium kalium = Kalium.Builder()
        .setQueue(new KaliumKafkaQueueAdapter("localhost:9092"))
        .build();
```

## Starting and stopping Kalium
Once a kalium instance was instantiated, it needs to be started in order to post and react to objects.
Start Kalium by calling 

``` java
    kalium.start();
```

Stop Kalium by calling
``` java
    kalium.stop();
```

## Posting objects
Once a kalium was started you can start posting objects to be processed by methods who react to an object of the same type. Posting an object does not define how that object is going to be consumed. An object can be processed by more than one methods, simultaneously and in arbitrary order. 
When posting object, kalium will take care of serialization of that object. Currently, objects will be serialized as JSON object. As such, it's highly recommended to use POJOs that are pretty simple and relatively "flat".

Here's a simple example. Imagine we're building an e-commerce site where we need to process payments. To process payments, we're using kalium. We would like to process payments that are created by a user on our website. Let's assume we're using object of type ```Payment``` which capture some information about the issued payment.

To post an object use the following syntax:
``` java
    Payment payment = new Payment(fromBuyer,toSeller,amount);
    kalium.post(myObject);
```

Now that we posted an object let's define a reaction for such object.


## Defining a reaction

Kalium provides two ways to define a reaction

### Using a reactor class
A reactor class is a class with methods that are annotated with ```@On``` annotation. For example, the following reactor class has two methods that are annotated with ```@On```

``` java
public class PaymentProcessor {
    private Kalium kalium;

    public PaymentProcessor(Kalium kalium) {
        this.kalium = kalium;
    }

    @On
    public void processPayment(Payment payment) {
        // Do something with the payment, e.g. call Stripe to make the actual payment
        payment.processed = true;
        kalium.post(payment);
    }

    @On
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

By adding a reactor to a kalium instance, your app can start reacting to objects that are posted to Kalium. **By design, each object will be processed by only one instance of a reactor class**. For instance, if you're trying to create a scalable Payment Processing service, using the logic provided in the example above, you can launch multiple instances of Kalium that uses the same reactor class, ```PaymentProcessor```. In such setup, a posted object of type ```Payment``` will be processed by only one Kalium instance.
This is achieved by leveraging Kafka's Consumer Group concept under the hood.

You can add as many different reactor instances as you like.

### Using a lambda expression
Simply by using ```.on(...)``` method you can define a reaction to an object of a particular type.
```.on(...)``` should be called before starting kalium. Here's a simple example:

``` java
    Kalium kalium = Kalium.Builder()
        .setQueue(new KaliumKafkaQueueAdapter("localhost:9092"))
        .build();
    kalium.on(Payment.class, payment -> {
        // Do something with the payment, e.g. call Stripe to make the actual payment
        payment.processed = true;
        kalium.post(payment);
    },"PAYMENT_PROCESSOR");

    kalium.start()
```

In the example above, only one kalium instance and lambda expression will 