# FreeCAD Library Workbench

## Python propose for Standard Part file


  `import FreeCAD`
  `from ObjectWasher import Washer`
  `class iso_7092(Washer):`
    
      `# The object from the washer ISO 7092 with all the information necessary for the creation of the washer object`

      `def __init__(self):`

          `Washer.__init__(self)`

      `def basicInfo(self):`

          `self.description = {`
              `"en" : "Plain Washer",`
              `"es" : "Arandela plana",`
          `}`
          `self.norm = "ISO 7092"`
          `self.oldnorm = "ISO 7092"`
          `self.manufacturer = ""`
    
      `def GuiInfo(self):`

          `#self.icon = ""`
          `self.icon = FreeCAD.getHomePath() + "Mod/Library/Resources/icons/Washer.svg"`
          `self.drawing = ""`
    
      `def geometricalInfo(self):`

          `self.dimensionConfig = ["d1", "d2", "h"]`
          `self.possibleDiameters = ["1,6", "2", "2,5", "3", "4", "5", "6", "8", "10", "12", "(14)", "16", "20", "24", "30", "36"]`
          `self.dimensions = {`
               `#       d1    d2    h `
              `'1,6': (1.7, 3.5, 0.35),`
              `'2': (2.2, 4.5, 0.35),`
              `'2,5': (2.7, 5, 0.55),`
              `'3': (3.2, 6, 0.55),`
              `'4': (4.3, 8, 0.55),`
              `'5': (5.3, 9, 1.1),`
              `'6': (6.4, 11, 1.8),`
              `'8': (8.4, 15, 1.8),`
              `'10': (10.5, 18, 1.8),`
              `'12': (13, 20, 2.2),`
              `'(14)': (15, 24, 2.7),`
              `'16': (17, 28, 2.7),`
              `'20': (21, 34, 3.3),`
              `'24': (25, 39, 4.3),`
              `'30': (31, 50, 4.3),`
              `'36': (37, 60, 5.6)`
          `}`

    
      `def materialInfo(self):`

          `self.PosibleMaterial ={`
              `'200 HV A2': "",`
              `'200 HV A4': "",`
              `'200 HV F1': "",`
              `'200 HV C1': "",`
              `'200 HV C4': "",`
              `'St 200 HV': "",`
              `'St 300 HV': "",`
          `}`

      `def basicGeometry(self, obj, objInfo):`

          `import Part, FreeCAD, math`
          `from FreeCAD import Base`

          `d1 = objInfo().d1()`
          `d2 = objInfo().d2()`
          `h = objInfo().h()`

          `# Definition of the dimensional properties`

          `obj.addProperty("App::PropertyLength","Dmin","ISO_7092","Diameter minimum from the ISO 7092").Dmin = d1`
          `obj.addProperty("App::PropertyLength","Dmax","ISO_7092","Diameter maximum from the ISO 7092").Dmax = d2`
          `obj.addProperty("App::PropertyLength","Thickness","ISO_7092","Thickness from the ISO 7092").Thickness = h`

          `# Definition points from section`

          `center = Base.Vector(0,0,0)`

          `# Definition edges from section`

          `c1 = Part.makeCircle(obj.Dmax.Value/2, center, Base.Vector(0,0,1))`
          `c2 = Part.makeCircle(obj.Dmin.Value/2, center, Base.Vector(0,0,1))`

          `# Generation section face`

          `wire1 = Part.Wire([c1])`
          `wire2 = Part.Wire([c2])`
          `face1 = Part.Face(wire1)`
          `face2 = Part.Face(wire2)`
          `section = face1.cut(face2)`

          `# Extrude the section defined`

          `washer = section.extrude(FreeCAD.Vector(0,0,obj.Thickness.Value))`
        
          `#r.reverse()`

          `obj.Shape = washer`
    
      `def refineGeometry(self, obj, objInfo):`

          `pass`