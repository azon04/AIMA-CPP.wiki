This project is made for exercise in Book.
There are 4 main classes that related to how an agent interact with the environment. They are Agent, Sensor, Actuator and Environment Class. This three class have this rules :

* Agent has Sensor and Actuator.
* Sensor only detect the Environment object.
* Actuator can only change the Environment.

The additional class is PerformanceMeasurer. This class is used to compute the score of all agent's action in one timeframe (e.g. 1000 steps). 