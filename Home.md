# Geocoding Project Alessandro Sgrelli
this is a textual description of what the classes of this project are gonna do.


***
## GeocodingMeteo
This is the main class, its purpose is to handle all the other classes so that the program can work.

## SearchedLocation
This class has the purpose to get an input string from the user which will be the name or address of the location.
Its attributes are a String type and two double type which will represent the coordinates of the location searched.

## URLloader
This class is the one used to create the URL both for getting the location coordinates and the weather. 
To do so, I used a private static String which contains the API I needed, then I convert this URL into a String, I do an append method so both API and data and fixed together, and then I encode them to creare a new, more complete URL.
This process is applied to both location coordinates and weather.

## XMLloader
After a URL is created it is passed to this class which uses it to retrieve an XML document after granting the network connection.

## LocationHandler
This class takes the XML document created from by XMLloader and through an XPath, it takes out all the information we need, with an XPathExpression. When we have all we need, this class uses a Node to save the information we just got and does a println so that the user can see the coordinates of the city he or she wanted.

## Weather_extractor
It basically takes an XML file from a weather-station site and with and XPath it does a query on it to retrieve the weather, altitude, temperature and humidity of the location we searched. The process is the same as the LocationHandler one.


