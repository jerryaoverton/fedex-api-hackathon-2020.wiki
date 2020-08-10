
Drone URL 👍 https://fedex-economy-drone.herokuapp.com/

Every Drone should have this state machine installed in it. So this state machine logic flow is based on individual drone behavior

Register and Profile Update of Drone:

1. The app will initialize a unique ID for every Drone using UUID, which uses timestamp. So the ID wont be repeated.
2. The drone with its unique ID will be registered with smart contract.
3. After successful registration, Drone will seed itself with 100 coins from FedEX to participate into fedex economy with some initial amount.
4. Drone updates its profile to smart contract with details of its name, type of service, location and some key properties like max weight capacity that drone can carry, its type & duration it can fly between charging. 

