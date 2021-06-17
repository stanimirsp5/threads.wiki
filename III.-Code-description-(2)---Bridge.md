The logic for initializing the bridge and cars moving on it is placed in the `Bridge` folder.

![](https://i.ibb.co/Dbq1RNs/Screenshot-2021-06-17-at-23-40-59.png)

***

1. `Bridge.java` has four instance variables:
* `MAX_CARS_ON_BRIDGE` - bridge capacity
* `bridgeDirection` - is determined depending on the direction of the cars moving on the bridge. `None` by default
* `carsOnBridge` - monitors the number of cars moving on the bridge at the moment
* `isBridgeClosed` is boolean when `true` there is inspection going on and is not allowed for cars to cross the bridge. When is `false` cars can cross the bridge freely. 

![Bridge](https://i.ibb.co/xC1Qn1V/Screenshot-2021-06-17-at-23-44-47.png)

`Bridge` class has two important methods: `takeBridge()` and `leaveBridge()`. `takeBridge()` accepts three parameters: 
* `name` which is the number of the car, 
* `carDirection` direction in which the car is moving represented by enum `Direction` with 'Left', 'Right' and 'None` properties and
* `carGui`- reference of `CarGui` visual representation of a car  

`takeBridge()` controls when a car can move on the bridge and when must wait. When there is a car on the bridge for the first time enum `Direction` is `None` and then is set after the car's direction. The car must wait when its direction is different from the bridge direction, cars trying to cross the bridge are more than bridge capacity, or when the bridge is closed during an inspection. If all requirements are met the car move through the bridge. Then is called `carGui.runCar()` and animation for a car crossing the bridge is started.
`leaveBridge()` indicates when a car leaves the bridge by reducing `carsOnBridge` by one. When `carsOnBridge` reaches 0 cars on the bridge, all sleeping threads are notified to cross the bridge.

`update()` method comes from `Observable` interface which `Bridge` implements. What it does is listen for the beginning or ending of inspection and respectfully change the value of `isBridgeClosed` variable. 

***

2. `Car.java` 

![Car](https://i.ibb.co/3rw1ck8/Screenshot-2021-06-17-at-23-47-16.png)

Here is placed logic for the objects (cars) to move through the bridge. Cars are threads that are started in `Main`. When a thread is started is does the following things:
* initialize GUI for the car by calling `CarGui`
* from `Bridge` instance calls `takeBridge()`
* tricky one here is that animation of the cars crossing the bridge must finish before `leaveBridge()` to be called. To understand when animation is finished is used `setOnFinished()`. That method waits for running animation to finish and only after this it executes the code placed in its body. Namely, leaving the bridge and removing the passing car from the screen.

***

3. `StateContainer.java`

![StateContainer](https://i.ibb.co/ZYyJLgF/Screenshot-2021-06-17-at-23-49-25.png)

`StateContainer` is a singleton, object that's created just once, and its instance is sheared across the application. The need to create it came from the fact that there must be communication between `InspectorWorkProtocol` and `Bridge`. So when there is inspection and bridge must be closed `InspectorWorkProtocol` must alert `Bridge` for the cars to stop. That's happening through `StateContainer` which plays the role of means of communication between the two objects. `StateContainer` is initialized in `Main` and the constructor accepts an argument of type `Bridge`.

***

4. `Observable.java`

`Observable` interface follows the observable pattern. It has only one method accepting one argument `update(boolean isBridgeClosed)`. All objects implementing `Observable` interface will be notified when variable `isBridgeClosed` is changed. The moment when the update method is called is in `StateContainer`.