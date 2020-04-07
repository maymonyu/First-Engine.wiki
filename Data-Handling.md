## Classes
Each class will have a constructor and getters and setters for its fields.
##### Rule
Class describing a rule. which basically means it has two strings. A key, and a value.
Using the key we are mapping the data to its matching rule.
##### Cluster
Class describing a cluster and has the same fields as in the csv file: <br>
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

###### TODO

* Create Rule class
* Create Cluster class
* Create Location class

## Data Provider
Implementing functions:  void-> array of objects <br>
An interface containing a function for every object.<br>
Every function is suppose to read the objects and return an array of those objects.<br>
In total there are 3 different functions, one for each class: Cluster, Rule and Location.<br>

###### TODO

* Write the Rule function signature
* Write the Cluster function signature
* Write the Location function signature

## csv Provider
csv file->array/dictionary of objects <br>
A class implementing the Data Provider interface.<br>
The component first reads a csv file and and gets an array of the file's lines, using the node package `csv-reader`.
Afterwards, it converts an array of parsed lines of the csv file to an array of objects. <br>
Every object has its own function that will handle the data.<br>
In total there are 3 different functions, one for each class: Cluster, Rule and Location.

###### TODO

* Implement the Rule function signature
* Implement the Cluster function signature
* Implement the Location function signature