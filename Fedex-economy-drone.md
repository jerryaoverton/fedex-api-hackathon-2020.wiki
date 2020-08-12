
Drone URL 👍 https://fedex-economy-drone.herokuapp.com/

Every Drone should have this state machine installed in it. So this state machine logic flow is based on individual drone behavior

**Register and Profile Update of Drone:**

1. The app will initialize a unique ID for every Drone using UUID, which uses timestamp. So the ID wont be repeated.
2. The drone with its unique ID will be registered with smart contract.
3. After successful registration, Drone will seed itself with 100 coins from FedEX to participate into fedex economy with some initial amount.
4. Drone updates its profile to smart contract with details of its name, type of service, location and some key properties like max weight capacity that drone can carry, its type & duration it can fly between charging. 

**Find and Do a job:(API integrated)**


1. Drone will listen for orders in active state.

2. Once a new job is broadcasted,Drone will get customer address where the order will be delivered and use FedEx API to validate if the address is valid. Only orders with valid shipping address will be processed, rest will be marked as 'Invalid Address' and wont be processed further even by other drones (saving resources). 

** Assumption made :[ Once Drones are a part of FedEx economy, it will come under FEDEX_FREIGHT_PRIORITY service] **

3. Before picking up an order, Drone will check using FedEx Service Availability API, if "FEDEX_FREIGHT_PRIORITY" service is available between drone's location and customer location. If yes, drone will pick it up. If not, the order will remain open for other drones to validate.

4.Drone checks for the its current status (!=under maintenance and !=retired),order status (=active), delivery provider(=drone) and shipment weight (should be upto the capacity of the Drone) and picks up the order. Sets order status=inprogress, broadcast it. (prevents other drone to pick it up)

5. complete processing of the order, set order status=completed, broadcast it. Receive payment from user.

6. Maximum possible capacity of current drones is 5lbs, so for orders with weight more than that, drone sets status=operational_error and wont process it further.

7. Capacity of drone is randomly generated between 3lbs and 5lbs. 

**FedExAPI's used in this module:**
* Authentication API - to get token
* Address Validation API- to resolve address
* Service Availability API - to find if services are available between source and destination location

**Maintenance:**
1. If number of consecutive order is 3, then drone will go in for maintenance.
2. Gets list of all service providers who provides 'DroneMaintenance' service. If there is no service provider, Drone will process 3 more orders and check again.
3. If service providers are there, identify best service provider (who provides service in less rate)
4. Drone gets nearest fedEx location through FedEX location API.
5. Places an order to service provider to meet at FedEx location for servicing it.
6. Moves drone into maintenance mode.

**FedExAPI's used in this module:**
* Authentication API - to get token
* FedEx Locations Search API - to get location of nearest FedEX 


IN TESTING AND NOT DEPLOYED:
-----------------------------




Check and Pay for Maintenance:
1. check if the order for service from this drone is completed by the service provider. till then wait.
   to check if order for service request is completed:
   listen to all orders while status='under maintenance', check if the order is for drone and in completed status.

2. Once order is completed pay the service provider with maintenance fee, update drone's profile . Reset Drone's status to wait for new orders again.


FedExAPI's used:
1. Authentication API - to get token
2. Address Validation API- to resolve address
3. Service Availability API - to find if services are available between source and destination location
