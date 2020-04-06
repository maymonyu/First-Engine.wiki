### The Objects
Cluster - a class that describes a cluster and has the same fields as in the csv file.

### The Objects 

### Data Provider
A interface containing a function for every object. Every function is suppose to read the objects and return an array of those objects.

### csv Reader
csv file->array of lines <br>
A component which reads a csv file and returns an array of the file's lines, using the node package `csv-reader`.

### lines2Objects
array of lines->array of objects <br>
A component which contains functions that converts an array of parsed lines of the csv file to an array of objects objects.<br>
Every object has its own function that will handle the data.

### 