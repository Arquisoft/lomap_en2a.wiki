# Not DB usage

## Problem
When trying to launch the application from the rest api we encountered lots of problems: we were not able to keep the session authenticated and active once we made changes in the web app. Also, when granting access to the application to be able to append, write, read and control the user's pod, the access was given to the port of the webapp and not the one of the restapi, so problems of unathorized operations arised.

These errors made us realized that we were only using the restapi for connection purposes, as we were not currently using the database to store any information. Since the application must be decentralized and centralization was an optional feature in case of necessity, we decided to quit the DB and make a tradeoff between the connection problems of the restapi and the advantages of having a database.

## Advantages
* No connection problems regarding the restapi.
* Total decentralization of the application.

## Alternatives
The most logical alternative was to keep working on the connection issues, but it was taking longer than the time available so the alternative got discarded.