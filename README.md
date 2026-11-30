# EX.No.-2.2 CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date : 30-11-2026

## AIM: 

To create a 3Dmodel from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

### Step-1: Start Sketch command and Select the Plane  
1. Open Autodesk Fusion 360.
2. Create a new design file.
3. Click on Create Sketch.
4.Select the Top(XY) Plane.

<img width="1920" height="1080" alt="Screenshot 2026-11-29 211837" src="https://github.com/user-attachments/assets/b344fa36-c7c6-4b9a-99ac-b5a430eac55c" />


### Step-2: Create the Slot 
1. Select the Slot  > Center to Center Slot  tool from the Sketch toolbar.
2. Draw the slot with the distance between the points as 56mm.
3. Set the slot radius to 18mm.
4. Select Circle > Center Diameter Circle.
5. Draw two circles of diameter 16mm with the two points on the slot as center.
6. Click Finish Sketch. 

<img width="760" height="390" alt="WhatsApp Image 2026-11-30 at 21 20 10" src="https://github.com/user-attachments/assets/54c134d4-10eb-4b27-8077-deec06cebdb3" />


### Step-3: Extrude the Slot 
1. Select the Extrude command from the Solid toolbar.
2. Select the sketch of the region between the slot and the circles  .
3. Enter the extrusion distance as 8mm.
4. Press Enter to complete the extrusion.

<img width="830" height="774" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/98467cc5-25d6-473c-925f-e9b1bbccddb7" />


### Step-4: Create a New Sketch
1. Select Create Sketch from the toolbar to begin another sketch.
2. Select the top surface of the slot as the sketch plane.

<img width="574" height="616" alt="WhatsApp Image 2026-11-30 at 20 21 31" src="https://github.com/user-attachments/assets/fb2220b6-102e-4252-99f0-32bb4483579e" />


### Step-5: Draw the rectangular portion
1. Select the Rectangle  tool.
2. Draw a Rectangle at the top of the slot surface.
3. Set the length to 40mm and the width to 10mm.
4. Draw another rectangle of width 12mm forming a T shape across the slot surface.
5. Click Finish Sketch.

<img width="1002" height="503" alt="Screenshot (23)" src="https://github.com/user-attachments/assets/aaf43cb2-76ad-4df4-b1ff-4021b6aa2dd8" />

<img width="496" height="983" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/858dee92-6ad4-454b-8714-b3405210a04f" />


### Step-6: Extrude the Profile
1. Select the Extrude command from the Solid toolbar.
2. Select the rectangular sketch.
3. Enter 32mm as the extrusion distance.
4. Press Enter to complete the extrusion.

### Step-7: Chamfer
1. Select the Chamfer command from the Solid toolbar.
2. Select Equal distance chamfer
3. Click on the edge of the rectangular needed to chamfer.
4. Drag the arrow up to the required distance.
5. Press Enter to apply the chamfer.

<img width="759" height="465" alt="WhatsApp Image 2026-11-30 at 20 27 14" src="https://github.com/user-attachments/assets/0bcff7f4-0cab-4fcf-b7cf-341589680661" />


### Step-8:  Create a New Sketch 
1. Select Sketch > Create Sketch.
2. Choose the top surface of the rectangular profile.
3. Select Circle > Center Diameter Circle.
4. Draw concentric circles of diameters 30 mm and 20mm at a point as center which is 32mm away from the rectangular profile.
5. Draw two lines on the both sides of the rectangular profile using the line tool.
6. Click Constraints > Tangent , Select those lines, and the 30mm diameter circle to tangent those lines on both sides of the circle .
7. Click Finish Sketch.

<img width="1153" height="608" alt="Screenshot (20)" src="https://github.com/user-attachments/assets/a42a0320-9139-4c49-8946-89c9a0e7b690" />


### Step-9: Extrude the Profile
1. Select the Extrude command from the Solid toolbar.
2. Select the sketch of the profile except the 20mm diameter circle.
3. Set the Extrusion distance to 10mm.
4. Press Enter.
5. Again Select the Extrude command from the Solid toolbar.
6. Select the region between the 20mm and 30mm diameter circles.
7. Set the Extrusion distance to 10mm.
8. Press Enter to complete the extrusion.

<img width="830" height="774" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/94791af4-e058-4df5-bb0a-5ac8b6297dec" />


### Step-10: Create drawing file
1. Click File > New > Drawing.
2. Place the required views of the projection.
3. Mark the dimensions.

<img width="330" height="391" alt="WhatsApp Image 2026-11-29 at 15 59 20" src="https://github.com/user-attachments/assets/0762afda-4b4e-4f62-874d-e8431e64b5c6" />

## SKETCH

<img width="625" height="609" alt="Screenshot 2026-11-30 211132" src="https://github.com/user-attachments/assets/4ad3583a-460a-48d3-853a-a4cc7e1ecb98" />

## INPUT

<img width="519" height="478" alt="{1E9B2CD8-6AAC-4CA6-B352-15094B71714B}" src="https://github.com/user-attachments/assets/fcd5440a-adcb-40d2-b17d-7ac1974f762e" />


## OUTPUT:

<img width="957" height="675" alt="Screenshot 2026-11-30 211100" src="https://github.com/user-attachments/assets/83dac606-759d-4f82-b012-c81270590893" />


## RESULT: 
Thus, the 3D model is created from given isometric drawing.


