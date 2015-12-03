# Geocoso Project Alessandro Sgrelli
This is the second version of my program Geocode Project.
It's purpose is to recreate a weather retriever given the name of a city of place. When a name is given in, the program sends this information to googleMaps with some APIs, and it reads from that the latitude and longitude. then it sends these to the OpenWeather web sites and it retrieves the weather status, temperature, humidity, wind and pressure.


***
## Geocoso
This is the main class, its purpose is to handle all the other classes so that the program can work.

## Location
This class has the purpose to get an input string from the user which will be the name or address of the location.
Its attributes are a String type and two double types which will represent the coordinates of the location searched.

## Weather
With this class we are storing all the informations we need fro our studies.
It uses String and Double attributes and it stores temperature felt, minimum and maximum, humidity, pressure, wind and most important the status of the weather.

## CreateConnection
This is one of the most important class of the program; it creates the connection between our computer and the web sites we need in order to be able to read our informations. It takes a String as an input and it transforms it in a URL address that retrieves an XML file from the APIs we used.

## XMLLocation
This class uses an XPath to do a query on the location xml file from the Geocoding API. Using some XPathExpressions we are able to retrieve latitude, longitude and address of a specific place we are looking for, and after that, it stores those information in a Location instance we previously created.

## XMLWeather
This class has the purpose of finding and retrieving our informations with an XPath and some XPathExpressions. With the "findWeather" method, we are able to store all the things we need into a Weather instance and print them on the layout we created.

## WeatherGraphic
This is the graphic class of the program. It is composed by a fxml file and a GraphicController that we can use to personalize the entire program.
To do so we need to download the fxml from this site: http://gluonhq.com/open-source/scene-builder/



***
Go to the GitPage: http://alesgrelli.github.io/Geocoso3-continuation
