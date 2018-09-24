## Objective : 

The Objective of the Project is to Modify the MyMapsActivity class to display user’s current location with a marker on the mapalong with coordinate details (lat,long) .


## Code Explanation :

Create Google Maps Api using which we have the Api key which is required for the location application 

![API key](https://github.com/PrakashRavella/CS5551_Team_06_ICP/blob/master/ICP%205/Documents/API%20Key%20Generation.PNG)



### Changes in the AndroidManifest.XML

````
 android:theme="@style/AppTheme">
        <meta-data
            android:name="com.google.android.geo.API_KEY"
            android:value="AIzaSyCzbeJfsUoOJHOadR62xLPPC5swVpDTSxY" />
        <meta-data
            android:name="com.google.android.gms.version"
            android:value="@integer/google_play_services_version" />

````
In the Activity Main File 

In order to take the acees to location and giving back to application we use the following code 

````
 protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_my_maps);
        // Obtain the SupportMapFragment and get notified when the map is ready to be used.
        SupportMapFragment mapFragment = (SupportMapFragment) getSupportFragmentManager()
                .findFragmentById(R.id.map);
        if (checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION) != PackageManager.PERMISSION_GRANTED) {
            requestPermissions(new String[]{Manifest.permission.ACCESS_FINE_LOCATION},1);
        }
        mapFragment.getMapAsync(this);
````

TO get the Location of the user we have created onMapReady Function where we have created the Location manager variabale 

````
public void onMapReady(GoogleMap googleMap) {
        // Add a marker in Sydney, Australia,
        // and move the map's camera to the same location.
        if (checkSelfPermission(Manifest.permission.ACCESS_FINE_LOCATION) == PackageManager.PERMISSION_GRANTED) {
            LocationManager lm = (LocationManager) getSystemService(Context.LOCATION_SERVICE);
            Location lc = lm.getLastKnownLocation(LocationManager.GPS_PROVIDER);
            if (lc != null) {
                LatLng sydney = new LatLng(lc.getLatitude(), lc.getLongitude());
                googleMap.addMarker(new MarkerOptions().position(sydney)
                        .title("Latitude :"+lc.getLatitude()+" , Longitude :"+lc.getLongitude()));
                googleMap.moveCamera(CameraUpdateFactory.newLatLng(sydney));
            }
        }
    }
}
````

To get the lattitibe anf longitude values to the the location we have writeen the code 

````
 .title("Latitude :"+lc.getLatitude()+" , Longitude :"+lc.getLongitude()));

````

## Output :   
Initial Screen 

![](https://github.com/PrakashRavella/CS5551_Team_06_ICP/blob/master/ICP%205/Documents/Output%201.png)


Camera :  
![](https://github.com/PrakashRavella/CS5551_Team_06_ICP/blob/master/ICP%205/Documents/Output%202.png) 

In this we have got the user location details and also the lattitide and longitude of the location 

![](https://github.com/PrakashRavella/CS5551_Team_06_ICP/blob/master/ICP%205/Documents/Output%204.png)

## COnclusion : 

Using the Googlr Map Api and Location Manager We have Solved the Problem In the ICP

## References 
1. https://cloud.google.com/maps-platform/







