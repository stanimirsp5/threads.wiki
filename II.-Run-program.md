Start program from the main method in Main.java. The main method is doing several things:
* Initialize and start GUI in a separate thread.
* Initialize bridge 
* Creates singleton named StateContainer and pass bridge as a reference in StateContainer's constructor
* Call initServerAndClients() method which initializes and starts Server (ChatServer) and Clients (Inspectors) on separate threads.
* Creates thread pool with ten threads that execute the cars. This is done for optimization purposes. So as not to be necessary new thread to be created for every car to run. In that case, ten threads are created and only they run the cars. If one thread finish a task it's not destroyed but waits to be notified for another task
* Initialize array of cars and pass bridge instance, car name, direction (left or right side of the bridge), and position number (prevents car UI collision)

The main method fires all of these and now follows an explanation of each of them. 









