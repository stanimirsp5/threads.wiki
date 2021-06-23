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

`Inspector` class represents the _Client_. First, from the `createInspector()` method is created the GUI for the chat by initializing the `ChatWindowFactory`. Then is established connection with the _Server_ and communication begins. `ClientListener` class takes care that every _Client_ can receive a message from the _Server_ and send it to the other _Clients_. For every `Inspector` there is one `ClientListener` running on a separate thread. It reads output from the server and prints it on the chat window on each inspector.

![Inspectors](https://i.ibb.co/3dKCFjm/Screenshot-2021-06-21-at-18-27-14.png)

 It's important for `ClientListener` to runs on a separate thread because when the client is waiting for input from e.g the user it's called `wait()` on the client thread, he is `frozen` client can't do any action further. So when client1 sends a message, the server receives and forwards it to other clients. Unfortunately, they wouldn't receive a response from the server, because they are waiting for user input. That's why there must be two threads for the client - the first processing the user input and the second server output. Otherwise, other clients will always waiting for user input and would miss the server output.

![ClientListener](https://i.ibb.co/z68gCZM/Screenshot-2021-06-21-at-18-55-11.png)


***

4. `InspectorWorkProtocol.java`

`InspectorWorkProtocol` defines rules and syntax of communication between the _Clients_. 
It has two methods: `processInput()` and `updateStateContainer()`. `processInput()` is called from `ServerThread` and accepts as arguments - client message and client distinguishable number. Its main task is to processes the client message accordingly _chat mode_ and to return it. _Chat mode_ defines whether the _protocol_ is activated or not, if not the _clients_ can communicate freely otherwise they must follow certain rules and requirements of the protocol according to his _state_. 

![InspectorProtocol](https://i.ibb.co/CzyqJzt/ip.png)

The state of protocol is indicated in `ProtocolStates` enumeration.
* `INSPECTORCHAT` - activation on _chat mode_ (protocol) from any _client_
* `GIVENRESPONSE` - given response _Yes_ or _No_ from other _clients_ or activation the chat mode
* `STOPCARMOVEMENT` - the start of the inspection and suspending the car movement
* `FREECHAT` - free chat between _clients_

![protocol state](https://i.ibb.co/0BPk7x4/pstate.png)
 