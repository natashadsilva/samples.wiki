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

All Edgent applications, or topologies start with a data source. In this example, our data source is the sensor, so we will use the PI4J libraries to communincate with the sensor.

If you do not have a sensor to connect to your pi, you can use the provided `SimulatedSensor` class. 


##### Reading data from the HCSR04 sensor.

As mentioned earlier, the RangeSensor class generates distance readings from the sensor. 
To do this, we must first connect the sensor to the pi, then use the PI4J libraries to communicate with the sensor from our java code.
1. Hook up your sensor to your hardware.  Here is a good tutorial on [how to connect your HCSR04 sensor to your Pi](http://www.modmypi.com/blog/hc-sr04-ultrasonic-range-sensor-on-the-raspberry-pi). You can ignore the Python portion of the tutorial.
2.The sensor sends a sonic signal and times the echo to measure distance.
We do this by sending a signal to the trig pin, then timing how long it takes to detect the reflected sonic wave on the echo pin (this is sonar). The time to signal detection divided by the speed of sound, gives the distance the signal traveled. Below are some of the basic steps taken using Pi4J in the range sensor which would apply to many sensors.

The interesting part of this class is it's get() method, which will be called periodically to get a reading from the sensor.  The `get()` method, in turn, generates a reading by triggering the sensor on the trig pin and then calculating how long it takes for the echo pin to detect the signal.

First, create a GPIO Controller and assign pin numbers ([Check out the non-standard pin diagrams](http://pi4j.com/pins/model-2b-rev1.html)):
```
     Pin echoRPin = RaspiPin.GPIO_05; // PI4J custom numbering (pin 18 on RPi2)
     Pin trigRPin = RaspiPin.GPIO_04; // PI4J custom numbering (pin 16 on RPi2)
```
Set up the RangeSensor class to use the pins for input and output: 
```
 private final static GpioController gpio = GpioFactory.getInstance();

 public RangeSensor(Pin echoRPin, Pin trigRPin) {
      this.echoPin = gpio.provisionDigitalInputPin( echoRPin );
      this.trigPin = gpio.provisionDigitalOutputPin( trigRPin );
} 
```
Next, poll the sensor for data.
First, send a signal from your trig pin. This sets your echo pin to a high state and sends a sonic signal: 
```
  this.trigPin.high();
  //Sleep for 10 microseconds
   Thread.sleep(0, 10000);
   this.trigPin.low();
  
```
Then, Measure how long the echo pin stays on high to indicate how long it takes to receive the reflected sound signal: 

```
@Override
public Double get() {
     return getDistance();
}

public Double getDistance() {
        triggerSensor();

        long reboundTimeMicroSeconds = getSignalDuration();
        Double distance = reboundTimeMicroSeconds * SPEED_OF_SOUND / (2 * 10000); // gives
                                                                                  // distance
                                                                                  // in
                                                                                  // cm
        return distance;
}

```

The `getDistance()` method, in turn, triggers the sensor to send a signal and computes the distance the signal travelled.

Now our class is ready to be used in an Edgent application.

These data sources are represented as instance of a `Supplier` class.  Instances of the `Supplier` class have a `get()` method that return data when called. In this case, our data source is the input from our sensor.  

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

