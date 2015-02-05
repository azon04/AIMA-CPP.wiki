This project is made for exercise in Book.
There are 4 main classes that related to how an agent interact with the environment. They are Agent, Sensor, Actuator and Environment Class. This three class have this rules :

* Agent has Sensor and Actuator.
* Sensor only detect the Environment object.
* Actuator can only change the Environment.

Basically, default Agent in the Class means Reflex Agent in the book. There are another agents implemented in this repo.

1. Randomized Reflex Agent (see exercise 2.11b)
2. Randomized Reflex Agent with State (see exercise 2.11d - My idea)
3. Reflex Agent with State (see exercise 2.10b)

The additional class is PerformanceMeasurer. This class is used to compute the score of all agent's action in one timeframe (e.g. 1000 steps) (see Page 38). 