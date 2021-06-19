1. GUI
For graphical user interface is used JavaFX framework and firing all graphics begins from `MainGui`

![Gui dir](https://i.ibb.co/D8sZJ2K/Screenshot-2021-06-19-at-13-23-15.png)

 * `MainGui.java`
      `MainGui` extends Application which is the main entry point for JavaFX applications. It constricts an instance of the Application class and calls `start()` method to run the application. start() method is called on the JavaFX Application Thread which waits for the application to finish and freezes all other processes. That's why it's important to run it on a separate thread so the other part of the application continues running.
 * `BridgeGui.java`
      Has one method `initBridge()` which draws a bridge on screen. Interesting here is using of `Platform.runLater()` - UI can be updated only from JavaFX Application Thread when initializing Bridge we are on the main thread. `runLater()` method helps us to send UI changes in JavaFX Application Thread.
![bridge gui](https://i.ibb.co/PmGP0KV/image.png)
 * `CarGui.java`
      Draw rectangles(cars) and use `Platform.runLater()` same as in the `BridgeGui`. At the end of the car animation rectangle(car) is hidden to simulate leaving the bridge. Interesting here is using of property called `positionNumber` which prevents collision between cars. `positionNumber` set increasing coordinate values for cars when moving on the bridge.
    ![Car gui](https://i.ibb.co/g9FFx3j/image.png)
 * `ChatWindowFactory.java`
      Creates chat window for communication between inspectors. It has three methods `writeToTextArea()`,`initChatWindow()` and `disable()`.
`writeToTextArea()` writes on every initialized chat window's `textArea` and each message is on a separate line. `initChatWindow()` the name speaks very well what this method does. `disable()` disables `textField`, `submitButton` and shows `label` with warning text to the chat window of the inspector who requested the suspension of traffic on the bridge. Inspector's chat window is disabled until he receives a response from the inspector on the other side of the bridge.
![chat windows](https://i.ibb.co/42DmZcF/image.png) 