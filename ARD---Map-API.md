We will use the Google Maps API. We took this decision based on two points:
* Most of us are already familiar with it and know how to more or less use it.
* It has a great documentation.

As the API is an element that may be changed in the future, we will use the Adapter Pattern. This way our application will be independent of the API, and if for any reason we decide to move from Google Maps to another API, it will not impact our application.