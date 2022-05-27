

### Deployment

[Update AWS Guide Here](https://docs.aws.amazon.com/lambda/latest/dg/nodejs-package.html)
1. Clone repo and CD to selected lambda function folder i.e `putLocationData`
2. zip -r function.zip ./
3. On AWS create a empty lambda function and remove the index.js file
4. run `aws lambda update-function-code --function-name my-function --zip-file fileb://function.zip`
   - where `my-function` is the name of the lambda function you just created.
5. Reload your AWS page and you should see the files 


### Object Example::

#### Location
``` json
{
 "Id": "15751bba-ff7a-4f12-b52c-9bf1db0ac5ab",
 "About": "About String: Fitton Green Natural Area is a 308-acre recreation area near Corvallis, Oregon. It boasts three access points to its five mile long hiking trail. Dog-friendly and considered moderately challenging.\n\nVisit https://greenbeltlandtrust.org/conserving-land/fitton-green-natural-area/ for more information.",
 "Address": "321 hard street",
 "County": "Benton",
 "CountyURL": "/benton",
 "DisplayName": "Fitton Green",
 "FireDanger": {
  "LastUpdate": 1646868552,
  "Level": "Low"
 },
 "Images": [
  "https://kb4yg-website-images.s3.us-west-2.amazonaws.com/fitton-green/fitton-green-1.jpg",
  "https://kb4yg-website-images.s3.us-west-2.amazonaws.com/fitton-green/fitton-green-2.jpg",
  "https://kb4yg-website-images.s3.us-west-2.amazonaws.com/fitton-green/fitton-green-3.jpg",
  "https://kb4yg-website-images.s3.us-west-2.amazonaws.com/fitton-green/fitton-green-5.jpg",
  "https://kb4yg-website-images.s3.us-west-2.amazonaws.com/fitton-green/fitton-green-6.jpg",
  "https://kb4yg-website-images.s3.us-west-2.amazonaws.com/fitton-green/fitton-green-7.jpg"
 ],
 "Latitude": 44.576171,
 "LocationURL": "/benton/fitton-green/fitton-green-3",
 "Longitude": -123.370791,
 "ParkingLotName": "Fitton Green 3",
 "ParkURL": "/benton/fitton-green",
 "RecreationArea": "Fitton Green",
 "TotalGeneral": 11,
 "TotalHandicap": 0
}
```

#### ParkingData
``` json
{
 "Id": "434dbdf6-33bf-4630-88de-a4d49020b09f",
 "ParkingLotId": "e3d3d8d8-e41c-4c00-a7f1-70da0c87cfdc",
 "Confidence": 80,
 "LastUpdate": 1645210697159,
 "OpenGeneral": 11,
 "OpenHandicap": -1,
 "Temp": 46.08,
 "UsedGeneral": 0,
 "UsedHandicap": -1
}
```

### End Points

##### GET getLocationData
``` json
{
  "path": "/",
  "httpMethod": "GET",
  "headers": {
    "Accept": "/",
    "Authorization": "eyJraWQiOiJLTzRVMWZs",
    "content-type": "application/json; charset=UTF-8"
  },
  "queryStringParameters": {
    "parkURL": "/benton/fitton-green"
  },
  "pathParameters": null,
  "requestContext": {
    "authorizer": {
      "claims": {
        "cognito:username": "the_username"
      }
    }
  },
  "body": "{\"Location\":\"Fitton Green 1\"}"
}
```
Arguments go in the "queryStringParameters" section with a format of argument name: argument value.

Possible Argument types and their returns:

Parking Lot name: Returns the recreation area, the About, and the images associated with that parking area in the following form
``` json
{
"RecreationArea": "Recreation_Area_Name",
"About": "Description_of_Recreation_Area",
"Images": "List_of_Links_to_Images",
"List" : "List_of_Parking_Lots_with_given_Name"
}
```
Recreation Area name: Returns almost the exact same as the parking lot name search but will a have a more full list of associated body items
```  json
{
"RecreationArea": "Recreation_Area_Name",
"About": "Description_of_Recreation_Area",
"Images": "List_of_Links_to_Images",
"List" : "List_of_Parking_Lots_with_given_Name"
}
```
county = "All": Special command to return a list of all counties in the database. 

``` json
{"Counties" : "List of County Names"}
```

county = County_Name : Returns all associated recreational areas and their associated parking lots. 
``` json
{
"County": "County_Name",
"Latitude": "Base_County_Latitude",
"Longitude": "Base_County_Longitude",
"List": ["List of Recreation_Area_Objects"]
}
```

Recreation Area Object:
``` json
{
"Recreation_Area": "Recreation_Area_Name",
"List": "List_of_Parking_Lot_Objects"
}
```
Parking Lot Object:

``` json
{
      "FireDanger": "Fire_Danger_Object",
      "Address": "Address_of_Parking_Lot",
      "Longitude":"Longitude_Coordinates_of_Parking_Lot",
      "County": "County_Name",
      "Latitude": "Longitude_Coordinates_of_Parking_Lot",
      "ParkingLotName": "Name_of_Parking_Lot",
      "DisplayName": "Name_for_Website_Display",
      "TotalHandicap": "Number_of_Handicap_Spots",
      "ParkURL": "url_of_Parking_Lot ",
      "RecreationArea": "Name_of_Recreation_Area",
      "TotalGeneral": "Number_of_General_Spots",
      "CountyURL": "URL_Extension_for_County",
      "About": "Description_of_Recreation_Area",
      "Id": "UUID",
      "Images": "List_of_images_of_recreation_Area",
      "LocationURL": "Url_of_Parking_Lot"
}
```
getParkingData function
``` json
{
  "path": "/",
  "httpMethod": "GET",
  "headers": {
    "Accept": "/",
    "Authorization": "eyJraWQiOiJLTzRVMWZs",
    "content-type": "application/json; charset=UTF-8"
  },
  "queryStringParameters": {
    "parkingLotId": "ID"
  },
  "pathParameters": null,
  "requestContext": {
    "authorizer": {
      "claims": {
        "cognito:username": "the_username"
      }
    }
  },
  "body": "{\"Location\":\"Fitton Green 1\"}"
}
```

Currently get parking data takes in a parking lot ID and simply returns the parking lot data. The parking lot data structure can be seen below. 
``` json
{
"Temp": "Temp_in_Fahrenheit",
"OpenGeneral": "Number_of_Spots_Open",
"Confidence": "Confidence_of_Prediction",
"ParkingLotId": "UUID_of_Parking_Lot",
"Id": "UUID_of_Data",
"UsedHandicap": "Number_of_Used_Handicap_Spots",
"LastUpdate": "Unix_time_of_Last_Update",
"UsedGeneral": "Number_of_Used_Spots"
}
```

