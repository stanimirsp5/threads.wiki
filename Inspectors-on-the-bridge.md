Inspectors on the bridge is a multithread, client/server program depicted by GUI written on Java.

***

1. Тask description

There is n number of cars from both sides of the one-way bridge trying to cross from one end to the other. The bridge has a maximum capacity of three cars at the same time and cars crossing it must be in same direction. Other cars must wait for crossing cars to pass only then they can try to cross the bridge. From time to time, due to depreciation, the bridge is subject to an inspection carried out by road inspectors on both sides of the bridge. They monitor for possible irregularities on the bridge and the road surface. To perform the inspection all the traffic must be stopped this is done by sending messages between the inspectors. Communication is carried out by a chat system. Firstly inspector from one side of the bridge must initialize inspection by sending a request to stop the traffic on the bridge, to the inspector on the other side of the bridge. The second surveyor must answer the stop request with "yes" or "no". If the answer is "yes" there is a green light for stopping the traffic on the bridge. At inspection time traffic is stopped and there aren't any moving cars on the bride. all are waiting for the inspection to over. After the inspection is done the inspectors resume traffic on the bridge again.

***

2. Run program and Code description

Start program from the main method in Main.java. The main method is doing several things:
* Initialize and start GUI in a separate thread.
* Initialize bridge 
* Creates singleton named StateContainer and pass bridge as a reference in StateContainer's constructor
* Call initServerAndClients() method which initializes and starts Server (ChatServer) and Clients (Inspectors) on separate threads.
* Creates thread pool with ten threads that execute the cars. This is done for optimization purposes. So as not to be necessary new thread to be created for every car to run. In that case, ten threads are created and only they run the cars. If one thread finish a task it's not destroyed but waits to be notified for another task
* Initialize array of cars and pass 













