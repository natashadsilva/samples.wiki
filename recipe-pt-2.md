


Apache Edgent (incubating*) is made for running analytics at the edge, but there are a lot of cases where you need a centralized streaming analytics hub–that’s where the Streaming Analytics service comes in. Using the IBM Streams-powered Streaming Analytics service opens you up to dozens of toolkits and several hundred operators that are already made to connect to the messaging servers and databases you care about, run the analytics you want, and much more. 

This recipe is going to pick up where our Apache Edgent on Pi to Watson IoT Platform recipe left off from.  In that recipe, you created an Edgent application running on your Raspberry Pi that is sending useful information to Watson IoT.  Now we want to connect to Watson IoT platform from the Streaming analytics service so that we can  do some back end processing.
The Watson IoT platform thus acts as a bridge between your edge device and the Streaming analytics service. 
This is a common pattern - develop your edge analytics application, send the data to the Watson Iot platform, and then retrieve that data from the Streaming analtyics service.




The best way to connect to Watson IoT Platfrom from IBM Streams is to use our IoT toolkit. This toolkit uses the streaming publish-subscribe model within IBM Streams applications to separate connectivity to the specific IoT service from analytical applications. The toolkit provides an independent application called `IotPlatform` that connects to the message hub and publishes streams for device events, device commands and device status (if supported by the message hub). Analytics applications then subscribe to device events and or commands of interest. The `IotPlatform` application handles all communication with Watson IoT Platform, so you don't have to configure a connection to the platform for every Streams application you create.  
The following diagram illustrates the flow of data from your edge device to your Streams application


To get data from the Watson IoT platform into your Streams application, you follow these steps,
1) Make sure your edge device is generating data and the IoT platform is receiving it. Steps to do so are described in the previous recipe.
2) Generate and save credentials needed to allow the `IotPlatform` application to connect to the Watson IoT platform.
3) Submit the `IotPlatform` application to the Streaming analytics service, or a local Streams instance
4) Develop your Streams application that subscribes to the stream of data originally published by your device.

To submit this application, you will need the following details from Watson IoT:

    org – Organization identifier (top-right of Watson IoT dashboard)
    authKey – API authorization key (retrieved in the last step)
    authToken – API authorization token (retrieved in the last step)
