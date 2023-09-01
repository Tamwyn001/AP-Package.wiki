This allows you to transform a .dat file to a python list or write a .dat from a python list!

# How to
Just call the following functions in your `.py` scripts.

* `open_data(path : str)` takes a path and return a list of lines, where each line is a list of values.
* `write_data_to_file(path : str, data: list) ` takes a TamDat formated list and outputs a .dat file at the given path.

### 📗 TamDat Format
This is the format used by the python script to carry the file content over the code. It takes a form of a python `list`.

In an abstract way we have

* `Value `: .dat entry value
* `Line` : Python list
* `Content` : Python list

Which implies:

     Content = (Line(Values)[])[]
     
Asuming we have a `.dat` that looks like this:

     1.0 0.1
     2.0 0.99
     3.0 0.98

The corresponding TamDat format is a python `list` in form:
 
     [[1.0 , 0.1] , [2.0 , 0.99] , [3.0 , 0.98]]