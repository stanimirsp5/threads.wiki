Inspectors on the bridge is a multithread, client/server program depicted by GUI written on Java.

***

I. Тask description

There is n number of cars from both sides of the one-way bridge trying to cross from one end to the other. The bridge has a maximum capacity of three cars at the same time and cars crossing it must be in the same direction. Other cars must wait for crossing cars to pass only then they can try to cross the bridge. From time to time, due to depreciation, the bridge is subject to an inspection carried out by road inspectors on both sides of the bridge. They monitor for possible irregularities on the bridge and the road surface. To perform the inspection all the traffic must be stopped this is done by sending messages between the inspectors. Communication is carried out by a chat system. Firstly inspector from one side of the bridge must initialize inspection by sending a request to stop the traffic on the bridge, to the inspector on the other side of the bridge. The second surveyor must answer the stop request with "yes" or "no". If the answer is "yes" there is a green light for stopping the traffic on the bridge. At inspection time traffic is stopped and there aren't any moving cars on the bride. all are waiting for the inspection to over. After the inspection is done the inspectors resume traffic on the bridge again.

***

II. Run program

Start program from the main method in Main.java. The main method is doing several things:
* Initialize and start GUI in a separate thread.
* Initialize bridge 
* Creates singleton named StateContainer and pass bridge as a reference in StateContainer's constructor
* Call initServerAndClients() method which initializes and starts Server (ChatServer) and Clients (Inspectors) on separate threads.
* Creates thread pool with ten threads that execute the cars. This is done for optimization purposes. So as not to be necessary new thread to be created for every car to run. In that case, ten threads are created and only they run the cars. If one thread finish a task it's not destroyed but waits to be notified for another task
* Initialize array of cars and pass bridge instance, car name, direction (left or right side of the bridge), and position number (prevents car UI collision)

The main method fires all of these and now follows an explanation of each of them. 

***

III. Code description

1. GUI
For graphical user interface is used JavaFX framework and firing all graphics begins from MainGui
 * MainGui.java
   MainGui extends Application which is the main entry point for JavaFX applications. It constricts an instance of the Application class and calls start() method to run the application. start() method is called on the JavaFX Application Thread which waits for the application to finish and freezes all other processes. That's why it's important to run it on a separate thread so the other part of the application continue running.
 * BridgeGui.java
    









