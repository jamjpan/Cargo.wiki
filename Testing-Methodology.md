# Core Tests
The functions Cargo::step() and RSAlgorithm::commit() are the core functions of the Cargo library. The first simulates the movement of the vehicles around the road network. The second assigns to the vehicles new schedules and routes.

## Cargo::step()
Function `int Cargo::step(int& ndeact)` returns the number of vehicles stepped, and outputs the number of deactivated vehicles after the step into `ndeact`. The function is expected to have the following behavior:
* "moves" vehicles a distance based on `Options.vehicle_speed'
* if the movement causes the vehicle to be at (or past) its destination, deactivate the vehicle
* if the movement causes the vehicle to be at (or past) one or more stops, do:
    * for each pickup, increase the vehicle's load by one; set the picked up customer status to Enroute
    * for each dropoff, decrease the load by one; set the customer status to Arrived
    * remove each stop from the vehicle's schedule

To test for correctness, we design a test scenario, call `step()` multiple times, and compare the result of the call against known expectations. The test scenario is as follows:
* The "road network" is a single line with five points. The points are labeled 0, 1, 2, 3, 4, 5 in order. The distances (in parentheses) are: 0 (2) 1 (2) 2 (2) 3 (2) 4 (3) 5. The total length of the line is 11 units.
* One vehicle and three customers are on the road. Their origin/destinations are:
    * Vehicle: orig=0, dest=5
    * Customer1: orig=1, dest=3
    * Customer2: orig=2, dest=4
* The vehicle's schedule is (node|type): (0|VehlOrig) (1|CustOrig) (2|CustOrig) (3|CustDest) (4|CustDest) (5|VehlDest).
* Three vehicle speeds will be tested: 3, 11, and 12. These speeds are enough to test the following cases:
    * Moving past a stop
    * Moving past multiple stops
    * Moving exactly to a stop
    * Moving past the vehicle's destination
    * Moving exact to the vehicle's destination
    * Moving immediately to the vehicle's destination
    * Moving immediately past the vehicle's destination

The expectations:
(Legend: lvn is "last-visited node"; nnd is "next-node distance")

| #step() | Speed=3                       | Speed=11                  | Speed=12                        |
| ------- | ----------------------------  | ------------------------- | ------------------------- |
| 1       | lvn=1, nnd=1, Cust1(p)        | Veh deact, all custs done | Veh deact, all custs done |
| 2       | lvn=3, nnd=2, Cust1(d), C2(p) | -                         | -                         |
| 3       | lvn=4, nnd=2, all custs done  | -                         | -                         |
| 4       | lvn=5, nnd=-1, Veh deact      | -                         | -                         |

## RSAlgorithm::commit()
Function RSAlgorithm::commit(...) returns true if a commit succeeds, and false otherwise. The function also outputs the synced route, the synced schedule, and the synced next-node distance. The function is the only write interface to the internal sqlite3 database for updating vehicle schedules and routes after they have been created. The function checks several properties of a commit before writing to the database. The checks are to keep the state of the simulation consistent.

The function takes the following parameters:
```
param1: std::vector<CustId>; the customers to add to vehicle
param2: std::vector<CustId>; the customers to remove from vehicle
param3: Vehicle; the vehicle to commit
param4: std::vector<Wayp>; the new route to replace vehicle's current route
param5: std::vector<Stop>; the new schedule to replace vehicle's current schedule
param6: std::vector<Wayp>; container to store the synced route
param7: std::vector<Stop>; container to store the synced schedule
param8: DistInt; container to store the next-node distance
```

The function is expected to have the following behavior:
* If the custs to add, custs to del, vehicle, new route, and new schedule are valid, then update the database with these values, output the synced route, schedule, and next-node distance, and return true.
* If either of the above are false, then don't modify the database and return false.

Here are the criteria for validity:
* Each customer to add must
    * not already be assigned
    * not have a status of CustStatus::Arrived
    * have an early time before the time of the commit
    * have both stops present in the new route and new schedule
    * have the dropoff time according to the new route be within late window
* Each customer to delete must
    * be assigned to the vehicle
    * have a status of CustStatus::Waiting
    * have both stops present in the current schedule
    * have no stops present in the new schedule
* The vehicle must have enough capacity > load + (custs_to_add - custs_to_del), and not have a status of VehlStatus::Arrived
* The new route must be able to "sync". Sync means that the vehicle is able to accept the new route based on its current position. The new route and the vehicle can become out-of-sync due to match latency. For example, the new route computation begins when the vehicle is at `x`; when the computation finishes, the vehicle is at `y`; but new route still starts at `x`, and might be impossible for the vehicle to follow. But if the new route starts off `x y z..` and the vehicle is already at `y`, the new route is still possible. The synced route drops the `x` and returns `y z ..`.

The test scenario follows:
todo