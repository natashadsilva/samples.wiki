


Apache Edgent (incubating*) is made for running analytics at the edge, but there are a lot of cases where you need a centralized streaming analytics hub–that’s where the Streaming Analytics service comes in. Using the IBM Streams-powered Streaming Analytics service opens you up to dozens of toolkits and several hundred operators that are already made to connect to the messaging servers and databases you care about, run the analytics you want, and much more. 

This recipe is going to pick up where our Apache Edgent on Pi to Watson IoT Platform recipe left off from.  In that recipe, you created an Edgent application running on your Raspberry Pi that is sending useful information to Watson IoT.  Now we want to connect to Watson IoT platform from the Streaming analytics service so that we can  do some back end processing.
The Watson IoT platform thus acts as a bridge between your edge device and the Streaming analytics service. 
This is a common pattern - develop your edge analytics application, send the data to the Watson Iot platform, and then retrieve that data from the Streaming analtyics service.