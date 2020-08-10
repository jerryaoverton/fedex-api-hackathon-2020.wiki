
Drone URL 👍 https://fedex-economy-drone.herokuapp.com/

Every Drone should have this state machine installed in it. So this state machine logic flow is based on individual drone behavior

Register and Profile Update of Drone:

1. The app will initialize a unique ID for every Drone using UUID, which uses timestamp. So the ID wont be repeated.
2. The drone with its unique ID will be registered with smart contract.
3. After successful registration, Drone will seed itself with 100 coins from FedEX to participate into fedex economy with some initial amount.
4. Drone updates its profile to smart contract with details of its name, type of service, location and some key properties like max weight capacity that drone can carry, its type & duration it can fly between charging. 


IN TESTING AND NOT DEPLOYED:
-----------------------------
Find and Do a job:
1. Drone will listen for orders in active state.

2. Once a new job is broadcasted, Drone checks for the status (=active), delivery provider(=drone) and shipment weight (should be upto the capacity of the Drone) and picks up the order. Sets order status=inprogress, broadcast it. (prevents other drone to pick it up)

3. complete processing of the order, set order status=completed, broadcast it. Receive payment from user.

4. Maximum possible capacity of current drones is 5lbs, so for orders with weight more than that, drone sets status=operational_error and wont process it further.

5. Capacity of drone is randomly generated between 3lbs and 5lbs. 
