1. GUI
For graphical user interface is used JavaFX framework and firing all graphics begins from MainGui
 * MainGui.java
   MainGui extends Application which is the main entry point for JavaFX applications. It constricts an instance of the Application class and calls start() method to run the application. start() method is called on the JavaFX Application Thread which waits for the application to finish and freezes all other processes. That's why it's important to run it on a separate thread so the other part of the application continue running.
 * BridgeGui.java
    