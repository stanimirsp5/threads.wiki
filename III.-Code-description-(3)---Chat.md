In `Chat` folder are placed classes for server, clients, and chat protocol.

![Chat](https://i.ibb.co/n6BvCkh/Screenshot-2021-06-17-at-23-56-44.png)

***

1. `Server.java`

`Server` class consists of only one method `runServer()`.   

In _try-with-resources_ is initialized `ServerSocket` listening for a specific port 4444. It must be in _try-with-resources_, because `ServerSocket` is not disposable, and in that way ensure that resource will be closed at the end of the statement. In `while` loop listen for the creation of a new client. After the connection between client and server is established `ServerThread` is initialized. Then

![Server](https://i.ibb.co/gdz9BJT/Screenshot-2021-06-19-at-13-24-34.png)

***

2. `ServerThread.java`


