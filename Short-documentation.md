There is a description of version 0.0.2.

# Classes

## `UniversityMap`
Abstract map of university. There are only rooms and defined distances between them. You can predefine it with following functions.

### Functions
* `addRoom(name: String)` add room with specific `name`. These names must be unique
* `connect(first: String, second: String, dist: Long)` connect to rooms with names: `first` and `second` with distance `dist`. `dist` is not necessary

## `UniversityFlowMap`
Abstract map of university. There are only rooms, defined distances between them and time that is needed to go to another room. You can predefine it with following functions.

### Functions
* `addRoom(name: String)` add room with specific `name`. These names must be unique
* `connect(first: String, second: String, dist: Long, time: Long)` connect to rooms with names: `first` and `second` with distance `dist` and time `time`. `dist` and `time` are not necessary

## How to find the best route?
Our program have several functions that can help you find the best route from one room to another.

### Functions
* `findRoute(map: UniversityMap, start: String, finish: String): List<String>` you must ONLY `UniversityMap`. Define the name of start room `start` and final room `finish` to find the best route. This function returns the list of rooms that will be your way
* `findAllRoutes(map: UniversityMap, start: String, finish: String): Set<List<String>>` same as previous function, but returns all possible best routes
* `FordFulkerson.fordFulkerson(map: UniversityFlowMap, start: String, finish: String): Long` function returns time that person will go from `start` room to `finish` room if he choose the best route. This function uses ONLY `UniversityFlowMap` 