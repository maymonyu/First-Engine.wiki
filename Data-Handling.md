## The Objects
##### Rule
class describing a rule. which basically means it has two strings. A key, and a value.
Using the key we are mapping the data to its matching rule.
##### Cluster
class describing a cluster and has the same fields as in the csv file: <br>
* ID
* hatzvara_quality
* Identification
* staying	
* profession
* number_of_buildings
* geo_buildings
* geo_buildings_new
* geo_buildings_assessment_summary


##### Location
class describing a location and has the same fields as in the csv file: <br>
* index	
* Points_x
* Points_y
* professions	
* tabu_owner
* names


## Data Provider
A interface containing a function for every object. Every function is suppose to read the objects and return an array of those objects.

## csv Reader
csv file->array of lines <br>
A component which reads a csv file and returns an array of the file's lines, using the node package `csv-reader`.

## lines2Objects
array of lines->array of objects <br>
A component which contains functions that converts an array of parsed lines of the csv file to an array of objects objects.<br>
Every object has its own function that will handle the data.

### 