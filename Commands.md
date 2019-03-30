# FreeCAD Library Workbench

## Commands

### Import Standard part

This command should provide the possibility of creating an Standard part at in the model. Two different possibilities should be available:

- BIM model: Create a new object in the active [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure).
- CAD Mechanical: working according Assembly workflow. Create a new object in a new [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure) and create a link to the object in the active [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure).

![image_6](https://github.com/fdomateu/FreeCAD_Library_WB/blob/master/Doc/images/library_standard_parts.PNG)

### Import Standard Assembly

This command should provide the possibility of creating an Standard set of Standard Part. An Standard set is a group of Standard parts as can be Screw, Washer and Nut. Two different possibilities should be available:

- Create a set of new objects in a [Part container](https://www.freecadweb.org/wiki/Std_Part). 
- Create a [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure) for each Standard part, a [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure) for the assembly of all parts and a link in the active [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure).

![image_7](https://github.com/fdomateu/FreeCAD_Library_WB/blob/master/Doc/images/library_standard_assembly.PNG)