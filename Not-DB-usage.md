# Not DB usage
## Problem
In the first place, we were not using a database since we were respecting the goal of the application of treating data in a decentralized way. The restapi component of our application was causing us lots of troubles and was wasting time that should had been devoted in other activities.

## Advantages
* Without the database we can get rid of the restapi and fix the problems that were slowing us down and distracting us from the real work we had to do.
* We totally fulfill the decentralized-data-treating requirement

## Disadvantages
* The fact of not using a database to store user's information slows us down, since we have to make the connection to the pod and wait until all the data is retrieved.
* Compromises availability as we are relying on the pod availability
