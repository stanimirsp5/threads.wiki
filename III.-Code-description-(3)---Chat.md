In `Chat` folder are placed classes for server, clients, and chat protocol.

![Chat](https://i.ibb.co/n6BvCkh/Screenshot-2021-06-17-at-23-56-44.png)

***

1. `Server.java`

`Server` class consists of only one method `runServer()`. It accepts new client connections even if there are already existing.

In _try-with-resources_ is initialized `ServerSocket` listening for a specific port 4444. It must be in _try-with-resources_, because `ServerSocket` is not disposable, and in that way ensure that resource will be closed at the end of the statement. In `while` loop listen for the creation of a new client. After the establishment of the connection between client and server, it's recorded in the `socket` variable. An instance of it is kept in array list collection. Then its started a new thread for every client connection.

![Server](https://i.ibb.co/gdz9BJT/Screenshot-2021-06-19-at-13-24-34.png)

***

2. `ServerThread.java`

`ServerThread` class is accepting the client's message, processes it, and sends a response back to the client. For every client is created a new instance of `ServerThread` running on a separate thread. It has three class parameters:
* `socket` - connection between client and the server
* `threadsList` - collection of all sockets
* `iwp` of type `InspectorWorkProtocol` - chat protocol between clients

First, in the `run()` method, a message is received from the client and it's saved in the `clientInput` variable. Then chat protocol is initialized. In while loop input from the client has been read from bytes into characters, processed through the chat protocol, and in `printToAllClients()` the message is printed back to all clients. 

![ServerThread](https://i.ibb.co/zXpkhRW/Screenshot-2021-06-19-at-17-45-44.png)


***

3. `Inspector.java`

`Inspector` class represents the _Client_. First, from the `createInspector()` method is created the GUI for the chat by initializing the `ChatWindowFactory`. Then is established connection with the _Server_ and communication begins. `ClientListener` class takes care that every _Client_ can receive a message from the _Server_ and send it to the other _Clients_. For every `Inspector` there is one `ClientListener` running on a separate thread. It reads output from the server and prints it on the chat window on each inspector. It's important for `ClientListener` to runs on a separate thread because...