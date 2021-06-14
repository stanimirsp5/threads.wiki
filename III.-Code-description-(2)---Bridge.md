The logic for initializing the bridge and cars that are moving on it is placed in `Bridge` folder.

***

1. `Bridge.java` has four instance variables:
* `MAX_CARS_ON_BRIDGE` - bridge capacity
* `bridgeDirection` - is determined depending on the direction of the cars moving on the bridge. `None` by default
* `carsOnBridge` - monitors the number of cars moving on the bridge at the moment
* `isBridgeClosed` is boolean when `true` there is inspection going on and is not allowed for cars to cross the bridge. When is `false` cars can cross the bridge freely. 

2. `Bridge` class has two important methods: `takeBridge()` and `leaveBridge()`. `takeBridge()` accepts three parameters: 
* `name` which is number of the car, 
* `carDirection` direction in which the car is moving represented by enum `Direction` with 'Left', 'Right' and 'None` properties and
* `carGui`- reference of `CarGui` visual representation of a car  
`takeBridge()` controls when a car can move on the bridge and when must wait. When there is a car on the bridge for the first time enum `Direction` is `None`