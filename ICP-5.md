Name:                   **Vidyullatha Lakshmi Kaza**

ICP Repository:         **CS5551_Team1-1_ICP**

Class ID:               **26**

Email ID:               **vkrwc@mail.umkc.edu**

## **OBJECTIVE**
The main Objective is to display user’s current location with a marker on the map along with the coordinate details i.e, Latitude and Longitude details.

To complete this tutorial, we need a Google API key that's authorized to use the Maps SDK for Android. 

![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-5/Documentation/Google%20Map%20API.PNG)

Fragment element defines a **SupportMapFragment**to act as a container for the map and to provide access to the **GoogleMap** Object.

![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-5/Documentation/Activity%20Maps.PNG)

A marker is used to display the current location of the user.Latitude and Longitude details are also displayed along with the marker.mMap is the googleMap inheritance. "addMarker" object which is being inherited from the GoogleMaps class. When we tap over marker Latitude and Longitude will be displayed of that place.

**mMap.moveCamera(cameraUpdateFactory.newLatLongZoom(myLocation, 10f);**
If we don't use moveCamera method it will not be directly moved to the location eventhough it is marked over there.

![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-5/Documentation/MapsActivity.PNG)

Snapshot of the google map having the marker on the current location and displaying the latitude and longitude of the current location.
![](https://github.com/VidyullathaKaza/CS5551_Team1-1_ICP/blob/master/ICP-5/Documentation/Latitude%20%26%20Longitude.png)

