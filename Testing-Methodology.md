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

| #step() | Speed=3                       | Speed=11                     | Speed=12                        |
| ------- | ----------------------------  | ---------------------------- | ------------------------- |
| 1       | lvn=1, nnd=1, Cust1(p)        | lvn=5, nnd=0, all custs done | Veh deact, all custs done |
| 2       | lvn=3, nnd=2, Cust1(d), C2(p) | Veh deact                    | -                         |
| 3       | lvn=4, nnd=2, all custs done  | -                            | -                         |
| 4       | lvn=5, nnd=-1, Veh deact      | -                            | -                         |

## RSAlgorithm::commit()

# Other Tests