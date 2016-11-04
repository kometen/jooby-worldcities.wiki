After the database have imported all the entries in the text-file create the indexes on name, latitude and 
longitude. Otherwise the initial queries will be slower.

The following GET-request are defined:

```
http://localhost:8080/cities/:name
http://localhost:8080/cities/:latitude/:longitude
http://localhost:8080/cities/:latitude/:longitude/:kilometer
```

If kilometer is omitted it defaults to 20.

When a request is made to get all locations within a radius with latitude/longitude as center I first compute the latitude west and east and longitude south and north of the center using LatLng (https://github.com/JavadocMD/simplelatlng) and select all locations within this square.

Then I iterate this list and compute the distance (again using LatLng) and if the location is further away than radius it is removed. The remaining list is then returned.