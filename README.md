# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## AIM: 

To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
Step 1 – Create a new design
1. Open Autodesk Fusion 360.
2. Click File → New Design.
3. Save your project as Mechanical Linkage Assembly.
4. Change the workspace to Design.
5. Select Solid.
6. Set units to Millimeters (mm).
Important: Create each mechanical part as a separate Component using Create → New Component.
Step 2 – Create the yellow base plate
1. Click Create Sketch.
2. Select the XY plane.
3. Choose Polygon → Circumscribed Polygon or use the Line tool.
4. Draw a base plate approximately 100 mm × 65 mm.
5. Use the Line tool to create the required polygon shape.
6. Click Finish Sketch.
7. Select Extrude (E).
8. Enter a thickness of 5 mm.
9. Click OK.
10. Use Create → Hole to make mounting holes.
This creates the yellow bottom plate.
Step 3 – Create the two circular gears
1. Create a new component called Gear 1.
2. Select the top face of the base plate.
3. Click Create Sketch.
4. Draw a circle with a diameter of 30 mm.
5. Finish Sketch.
6. Extrude it by 8 mm.
7. Create another component called Gear 2.
8. Repeat the process with a 30 mm circle.
9. Position the two gears close to each other.
For actual working gear teeth, use the Fusion 360 Spur Gear add-in if available, instead of plain circles.
Step 4 – Create the blue connecting arms
1. Create a new component called Connecting Arm 1.
2. Select the XY plane.
3. Click Create Sketch.
4. Draw a long rectangular arm.
5. Suggested dimensions:
   - Length: 85 mm
   - Width: 12 mm
   - Thickness: 5 mm

6. Draw circles at both ends for bolt holes.
7. Finish Sketch.
8. Press E (Extrude).
9. Enter 5 mm.
10. Repeat for the second connecting arm.
Step 5 – Create the grey connecting rods
1. Create a new component called Connecting Rod.
2. Start a sketch on the XY plane.
3. Draw a narrow rectangle.
4. Make it approximately 55 mm long and 6 mm wide.
5. Draw circular holes at both ends.
6. Finish Sketch.
7. Extrude by 4 mm.
8. Create additional rods by copying the component.
Step 6 – Create the two red handles
1. Create a new component called Handle 1.
2. Select the XY plane and create a sketch.
3. Draw a long rectangle.
4. Suggested dimensions:
   - Length: 150 mm
   - Width: 15 mm
   - Thickness: 8 mm
5. Use Sketch → Fillet to round the outer end.
6. Finish Sketch.
7. Extrude by 8 mm.
8. Add a hole near the inner end for the pivot bolt.
9. Repeat for Handle 2.
You can use the same component dimensions for both handles.
Step 7 – Create bolts and nuts
1. Create a new component named Bolt.
2. Create a circle of 6 mm diameter.
3. Extrude it by 15 mm.
4. Create another sketch on the top face.
5. Draw a hexagon.
6. Extrude the hexagon by 4 mm.
7. Create a washer using two circles and Extrude.
8. Create a nut using a hexagon and a central hole.
Copy these components to the other pivot locations.
Step 8 – Assemble all the parts
This is an important step.
1. Keep the yellow base plate fixed.
2. Place the two gears on the base plate.
3. Position the blue arms over the gears.
4. Place the grey connecting rods between the arms and handles.
5. Position both red handles.
6. Add the bolts and nuts.

### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:
<img width="1162" height="498" alt="Screenshot 2026-12-04 174815" src="https://github.com/user-attachments/assets/5abfe702-f8bc-43f8-9ee2-fd084ec7f43a" />

<img width="797" height="470" alt="Screenshot 2026-12-13 100604" src="https://github.com/user-attachments/assets/4620580e-3224-46dd-a0c3-e2e485395393" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
