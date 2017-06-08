This recipe assumes that you have a Raspberry Pi configured with internet access and have installed Java 8.

First, install PI4J:

` curl -s get.pi4j.com | sudo bash`

Then, add this to your bashrc file so it is always set:
```
export PI4J_LIB=/opt/pi4j/lib/
echo "export PI4J_LIB=/opt/pi4j/lib/" >> ~/.bashrc
```

### Download Edgent

*Download a binary release*

1. Visit the [Edgent downloads page](http://edgent.apache.org/docs/downloads). 
2. In the Bunldes column, download a binary built release. At the time of writing, the latest was 1.1.0.
2. Unpack the downloaded bundle:
    `tar zxvf apache-edgent-X.X.X-incubating-XXX.tgz`
3. Set EDGENT Home to <edgent dir>/java8:
```
export EDGENT=<edgent_dir>/java8
echo "export EDGENT=<edgent_dir>/java8" >> ~/.bashrc
```

Or, *Download and build from source*

Visit the [Edgent getting started page](http://edgent.apache.org/docs/edgent-getting-started) for the latest instructions on downloading and building Edgent from source.

Then, set EDGENT Home to <edgent dir>/java8 using the steps described above.

#### Optional: Set up a development environment outside of Rasperry Pi

Follow instructions on Edgent getting started page.


#### 5. Getting Data from a Sensor on Your Pi
Now the real fun starts. As mentioned in the introduction, Apache Edgent is a micro-kernel style runtime that enables stream processing at the edge. A typical Edgent programming model involves reading data from one or more sensors, processing and transforming that data, then only sending necessary data over the network to a service like Watson IoT Platform. This section will focus on getting the sensor data.

All Edgent applications, or topologies start with a data source. These data sources are represented as instance of a `Supplier` class.  Instance of the `Supplier` class have a `get()` method that return data when called. In this case, our data source is the input from our sensor.  For this example, you have two options. You can use the provided `SimulatedSensor` class, or create your own class that reads data from your HCSR04 sensor. 
reate a sensor class to encapsulate the the logic of reading from the range sensor. The RangeSensor class implements the Supplier<Double> interface. It will provide the sensor reading value as a double in the get() method when it is called.

##### Option 1: Simulated sensor

Create a class called `SimulatedRangeSensor` to generate readings:

``` java

import java.util.Random;

public class SimulatedRangeSensor implements Supplier<Double> {
	private static final long serialVersionUID = 1L;
	Random rand;
	
	public SimulatedRangeSensor(){
		rand = new Random();
	}
	
      @Override
      public Double get() {
       // TODO Auto-generated method stub
           Double distance = 20 + rand.nextDouble() * 20 ;
           return distance;
      }

}
```


##### Option 2: Reading data from the HCSR04 sensor.

We've provided a sensor class to encapsulate the the logic of reading from the range sensor. Here is a link to the class here.

The interesting part of this class is it's get() method, which will be called periodically to get a reading from the sensor.

```
@Override
public Double get() {
     return getDistance();
}
```

The `getDistance()` method, in turn, triggers the sensor to send a signal and computes the distance the signal travelled.

Now our class is ready to be used in an Edgent application.

#### Sending Data to Watson IoT Platform from Edgent

First, follow these instructions to [register your device with the IoT platform](https://developer.ibm.com/recipes/tutorials/how-to-register-devices-in-ibm-iot-foundation/).  At the end of that exercise, you should have the following information:

```
org = <orgname>
type = <devicetype>
id = <deviceid>
auth-method = token
auth-token = <authtoken>
```

Save that information into a file called `device.cfg`.


##### Create the application


#### Run the application

#### See the data in the IoT platform

