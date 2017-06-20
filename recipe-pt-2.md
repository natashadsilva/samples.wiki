


Apache Edgent (incubating*) is made for running analytics at the edge, but there are a lot of cases where you need a centralized streaming analytics hub–that’s where the Streaming Analytics service comes in. Using the IBM Streams-powered Streaming Analytics service opens you up to dozens of toolkits and several hundred operators that are already made to connect to the messaging servers and databases you care about, run the analytics you want, and much more. 

This recipe is going to pick up where our Apache Edgent on Pi to Watson IoT Platform recipe left off from.  In that recipe, you created an Edgent application running on your Raspberry Pi that is sending useful information to Watson IoT.  Now we want to connect to Watson IoT platform from the Streaming analytics service so that we can  do some back end processing.
The Watson IoT platform thus acts as a bridge between your edge device and the Streaming analytics service. 
This is a common pattern - develop your edge analytics application, send the data to the Watson Iot platform, and then retrieve that data from the Streaming analtyics service.





The best way to connect to Watson IoT Platfrom from IBM Streams is to use our IoT toolkit. This toolkit uses the [streaming publish-subscribe model](https://developer.ibm.com/streamsdev/?p=10935) within IBM Streams applications to separate connectivity to the specific IoT service from analytical applications.  The toolkit provides an independent application called `IotPlatform` that connects to the message hub and publishes streams for device events, device commands and device status (if supported by the message hub). Analytics applications then subscribe to device events and or commands of interest. The `IotPlatform` application handles all communication with Watson IoT Platform, so you don't have to configure a connection to the platform for every Streams application you create.  
The following diagram illustrates the flow of data from your edge device to your Streams application


To get data from the Watson IoT platform into your Streams application, you follow these steps,
1) Make sure your edge device is generating data and the IoT platform is receiving it. Steps to do so are described in the previous recipe.
2) Generate and save credentials needed to allow the `IotPlatform` application to connect to the Watson IoT platform.
3) Submit the `IotPlatform` application to the Streaming analytics service, or a local Streams instance

After you have completed those steps, there should be multiple streams published by the IotPlatform app that are available for consumption by any Streams application running in the same instance.  So you can develop your Streams application in SPL, Java or Python that subscribes to the stream of data originally published by your device. 



Now that we have verified that data is being received from Streams, let's demonstrate how to get that data into an application.  We will write a Streams application in Java that ingests the data that was published from Edgent, and also sends commands back to the Edgent application.  You can use Python or SPL to create this application if that is your preference.  Some familiarity with the Java Application API would be helpful.

## Set up your Streams environment
We will use Streams Studio for development.  Set up your workspace for development by following these instructions to [Integrate the Java API with Streams Studio)(http://ibmstreams.github.io/streamsx.documentation/docs/4.1/java/java-appapi-devguide/#setting-up-environment). You can skip the sections on running and importing the samples if you like.

- Create a new project: File> New>Java>Java Project, call it EdgentIOT
- Add dependencies to your classpath:
    - If you are using Streams 4.2. or later, add $STREAMS_INSTALL/toolkits/com.ibm.streamsx.iot/lib/com.ibm.streamsx.jar
    - If you are using an earlier version of Streams, you need to download 4 open source IBM Streams toolkits to help us. Download and unpack each release tar ball in a toolkits directory. I recommend $HOME/toolkits. The following links are to releases that are compatible with each other and have been tested to work with this tutorial.

    com.ibm.streamsx.iot – https://github.com/IBMStreams/streamsx.iot/releases/tag/v0.7.0
    com.ibm.streamsx.datetime – https://github.com/IBMStreams/streamsx.datetime/releases/tag/v1.1.1
    com.ibm.streamsx.topology – https://github.com/IBMStreams/streamsx.topology/releases/tag/v1.1.2
    com.ibm.streamsx.json - https://github.com/IBMStreams/streamsx.json/releases/tag/v1.1.1
   - Add the jars to your application build path:
     - $HOME/toolkits/com.ibm.streamsx.iot/lib/com.ibm.streamsx.iot.jar
     - $HOME/toolkits/com.ibm.streamsx.datetime/lib/com.ibm.streamsx.datetime.jar
     - $HOME/toolkits/com.ibm.streamsx.topology/lib/com.ibm.streamsx.topology.jar


To submit this application, you will need the following details from Watson IoT:

    org – Organization identifier (top-right of Watson IoT dashboard)
    authKey – API authorization key (retrieved in the last step)
    authToken – API authorization token (retrieved in the last step)
