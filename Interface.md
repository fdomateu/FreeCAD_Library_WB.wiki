# FreeCAD Library Workbench

## Preferences

The user should be able to configure, at least, two things:
1. The collection directory.
    - Today the construction design teams are using a "working space" which is at a server. To start, developing a workbench which can choose a local directory or a directory from a local server should be the goal. The library workbench should allow that each project can have a different reduced collection of parts to avoid problems as two designers using different standards, a common problem nowadays.
    - Use a default collection integrated in the Library Workbench should also be allowed as alternative.
2. The way how should be introduced the part to the model. 
    - The Architects and engineers from the construction sector are working with BIM models where the assemblies are defined by building levels, MEP installations, etc. One BIM file has many different objects. The user should be able to introduce an standard part as today the [PartDesign Workbench](https://www.freecadweb.org/wiki/PartDesign_Workbench) creates the [Part](https://www.freecadweb.org/wiki/Std_Part/en) and [Body](https://www.freecadweb.org/wiki/PartDesign_Body) objects.  
    - The mechanical engineers are working using a file for each individual part and assembly. The Library workbench should be able to create a [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure) where the Standard part is created and generate a [Assembly link](https://github.com/realthunder/FreeCAD_assembly3/wiki/Concepts) in the active [Assembly](https://github.com/realthunder/FreeCAD_assembly3/wiki/Navigation) from the opened [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure).

![image_1](https://github.com/fdomateu/FreeCAD_Library_WB/blob/master/Doc/images/library_preferences.png)

## Task panels

### Initial task panel

As [PartDesign Workbench](https://www.freecadweb.org/wiki/PartDesign_Workbench), The Library workbench should have an initial task panel with the commands:
- Create Standard part.
- Create standard assembly.

### Task panel when Standard Part or Body is selected

When a Standard Part or [Body](https://www.freecadweb.org/wiki/PartDesign_Body) is selected at the [FreeCAD document tree](https://www.freecadweb.org/wiki/Document_structure), the task panels should be the same as the [PartDesign Workbench](https://www.freecadweb.org/wiki/PartDesign_Workbench) when a [Body](https://www.freecadweb.org/wiki/PartDesign_Body) is selected.

### Task panels for standard part creation

Once the action **Create Standard part** has been selected the task panel should provide:
- Tree widget to choose the collection family of the desired standard part
- Widget to select the desired standard part, the dimensions/type, the material, the refine level of the geometry, etc.
- The "encapsulate" widget to choose if the standard part has to be created in a new [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure), CAD mechanical, or in the currect [FreeCAD document](https://www.freecadweb.org/wiki/Document_structure), BIM model .

![image_2](https://github.com/fdomateu/FreeCAD_Library_WB/blob/master/Doc/images/library_task_panel.png)

## PopUp Window (Optional)

The philosophy from FreeCAD is working with Task panels. Even so, think on the possibility to design the workbench in a way that the user would be able to choose between working with task panels or PopUp windows should be considered. This feature would maximize the customization possibilities from FreeCAD.    

![image_3](https://github.com/fdomateu/FreeCAD_Library_WB/blob/master/Doc/images/ISO_7092_PopUp_Window.PNG)

## Toolbar

The toolbars which should be displayed when the Library workbench is activated are:
- Library tools: 
    - Create standard part
    - Create standard Assembly
- [PartDesign](https://www.freecadweb.org/wiki/PartDesign_Workbench) Tools:
    - [Create sketch](https://www.freecadweb.org/wiki/PartDesign_NewSketch)
    - [Edit sketch](https://www.freecadweb.org/wiki/Sketcher_EditSketch)
    - [Map sketch to face](https://www.freecadweb.org/wiki/Sketcher_MapSketch)
    - Additive tools
    - Subtractive tools
    - etc.