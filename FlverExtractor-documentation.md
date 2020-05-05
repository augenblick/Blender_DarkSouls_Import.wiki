# Documentation for the `FlverExtractor` class.

This basic documentation is meant to provide and overview of the `FlverExtractor` class.  The main functionality of the class is to allow for the exporting of .flver file data into a python class called a `Model`, which holds the mesh data stored within an .flver file.


## Table of Contents 
1. [Basic Use of the FlverExtractor Class](https://github.com/augenblick/Blender_DarkSouls_Import/wiki/_new#basic-use-of-the-flverextractor-class)
2. FLVER Filetype Overview
3. Overview of the Inner Workings of the FlverExtractor Class


***


## Basic Use of the `FlverExtractor` class

The FlverExtractor class resides within the flver_extractor module, and can be instantiated by calling its constructor, which takes no arguments.
```
extractor = FlverExtractor()
```
An .flver file can be associated with the file through use of the .load_file() method.  This method requires a string argument with the path and filename of the desired .flver file.
```
extractor.load_file("D:\DS1_Data\m2110B0A10.flver")
```
A file must be loaded before FlverExtractor can output a model.  Once a file has been loaded, a model can be obtained from it via the extract_model() method, which takes no arguments.  _The model returned will be based on the most recent .flver file loaded into the extractor using the load_file() method._
```
ds_model = extractor.extract_model()
```