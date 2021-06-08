1. GUI
For graphical user interface is used JavaFX framework and firing all graphics begins from MainGui
 * MainGui.java
      MainGui extends Application which is the main entry point for JavaFX applications. It constricts an instance of the Application class and calls start() method to run the application. start() method is called on the JavaFX Application Thread which waits for the application to finish and freezes all other processes. That's why it's important to run it on a separate thread so the other part of the application continues running.
 * BridgeGui.java
      Has one method initBridge() which draws a bridge on screen. Interesting here is using of Platform.runLater() - UI can be updated only from JavaFX Application Thread when initializing Bridge we are on the main thread. runLater() method helps us to send UI changes in JavaFX Application Thread.
![bridge gui](https://i.ibb.co/PmGP0KV/image.png)
 * `CarGui.java`
      Same as in the `BridgeGui`. Interesting here is using of property called `positionNumber`
    