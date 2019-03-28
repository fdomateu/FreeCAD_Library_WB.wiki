# FreeCAD Library Workbench

## Library collection

The Library collection can have an structure fix, pre-defined by the workbench or a customized structure. 

### Collection with defined structure

FreeCAD has a pre-defined collection tree in the workbench core. All standard parts will be storage at a common folder and the standard part information classes defined at the files will be derived from other internal class, Inheritance. FreeCAD will created the collection tree searching the children classes and not according any folder structure.

![image_5](https://forum.freecadweb.org/download/file.php?id=61245)   

### Collection with customized structure

The collection is a group of folders which can contain:

- Family of standard parts (Screws, Washers, Nuts, Profiles, Bearings, etc.)
- Standard part conformed by a the script file and a complementary file which can be imported but is not native from freeCAD (STEP, SAT, IFC, etc.).

FreeCAD should identify a family or subfamily folders as Python identify a function. The folder should have a initialization file which contains information as:

- Family Name.
- Parent Family.
- Family icon for the task panel three / collection folder system PopUp window.

```
Main collection directory
    |--Family 1 directory
    |       |--Subfamily 1.1 directory
    |               |--Family file definition (ex.: __init__.py)
    |               |--Standard part file
    |--Family 2 directory
    |     |--Family file definition (ex.: __init__.py)
    |--Family 3 directory
          |--Family file definition (ex.: __init__.py)
          |--Subfamily 3.1 directory 
                 |--Family file definition (ex.: __init__.py)
                 |--Standard part file
                 |--Standard part directory
                 |      |--Standard part file
                 |      |--STEP/SAT Model
          |--Subfamily 3.1 directory
                 |--Subfamily file definition (ex.: __init__.py)
                 |--Standard part file
                 |--Standard part file
```

The project [QElectroTech](https://qelectrotech.org/) is a good example of CAD tools with a collection of 2D elements (Standard parts).