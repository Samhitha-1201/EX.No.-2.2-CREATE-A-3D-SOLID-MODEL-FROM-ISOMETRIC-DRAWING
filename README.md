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

<img width="1920" height="1080" alt="Screenshot 2026-11-29 211837" src="https://github.com/user-attachments/assets/5328b2a2-2a15-4d61-aa0d-25b6d7091368" />


### Step-2: Create the Slot 
1. Select the Slot  > Center to Center Slot  tool from the Sketch toolbar.
2. Draw the slot with the distance between the points as 56mm.
3. Set the slot radius to 18mm.
4. Select Circle > Center Diameter Circle.
5. Draw two circles of diameter 16mm with the two points on the slot as center.
6. Click Finish Sketch. 

<img width="760" height="390" alt="WhatsApp Image 2026-11-30 at 21 20 10" src="https://github.com/user-attachments/assets/4445ba2c-d1a2-44db-8141-c7c9b70fb1b8" />


### Step-3: Extrude the Slot 
1. Select the Extrude command from the Solid toolbar.
2. Select the sketch of the region between the slot and the circles  .
3. Enter the extrusion distance as 8mm.
4. Press Enter to complete the extrusion.

<img width="830" height="774" alt="Screenshot (18)" src="https://github.com/user-attachments/assets/47e1e85a-a085-4e6f-9592-e9f114417489" />


### Step-4: Create a New Sketch
1. Select Create Sketch from the toolbar to begin another sketch.
2. Select the top surface of the slot as the sketch plane.

<img width="574" height="616" alt="WhatsApp Image 2026-11-30 at 20 21 31" src="https://github.com/user-attachments/assets/1a50b30c-157b-433c-b03e-54bdcbb0d888" />


### Step-5: Draw the rectangular portion
1. Select the Rectangle  tool.
2. Draw a Rectangle at the top of the slot surface.
3. Set the length to 40mm and the width to 10mm.
4. Draw another rectangle of width 12mm forming a T shape across the slot surface.
5. Click Finish Sketch.

<img width="1002" height="503" alt="Screenshot (23)" src="https://github.com/user-attachments/assets/a525624e-fc3f-4e68-8c70-665af6e08f5c" />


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

<img width="759" height="465" alt="WhatsApp Image 2026-11-30 at 20 27 14" src="https://github.com/user-attachments/assets/ebb9b363-8707-4b83-bb6f-ab3cef9deefb" />

	
### Step-8:  Create a New Sketch 
1. Select Sketch > Create Sketch.
2. Choose the top surface of the rectangular profile.
3. Select Circle > Center Diameter Circle.
4. Draw concentric circles of diameters 30 mm and 20mm at a point as center which is 32mm away from the rectangular profile.
5. Draw two lines on the both sides of the rectangular profile using the line tool.
6. Click Constraints > Tangent , Select those lines, and the 30mm diameter circle to tangent those lines on both sides of the circle .
7. Click Finish Sketch.

<img width="1153" height="608" alt="Screenshot (20)" src="https://github.com/user-attachments/assets/856d09f6-6ee5-4ff6-b677-3782d91c5a8c" />

<img width="496" height="983" alt="Screenshot (14)" src="https://github.com/user-attachments/assets/c94e1313-091e-4380-95bb-a6ce3f2432f1" />


### Step-9: Extrude the Profile
1. Select the Extrude command from the Solid toolbar.
2. Select the sketch of the profile except the 20mm diameter circle.
3. Set the Extrusion distance to 10mm.
4. Press Enter.
5. Again Select the Extrude command from the Solid toolbar.
6. Select the region between the 20mm and 30mm diameter circles.
7. Set the Extrusion distance to 10mm.
8. Press Enter to complete the extrusion.
### Step-10: Create drawing file
1. Click File > New > Drawing.
2. Place the required views of the projection.
3. Mark the dimensions.

<img width="330" height="391" alt="WhatsApp Image 2026-11-29 at 15 59 20" src="https://github.com/user-attachments/assets/8ad5eb00-46b6-4415-843a-9e9be21431cd" />

## SKETCH

<img width="625" height="609" alt="Screenshot 2026-11-30 211132" src="https://github.com/user-attachments/assets/1b3a3cd9-deb0-479a-b407-5d8eeb1f8117" />


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198523331-05ace360-502b-4569-b9b4-31c60e3cd554.png)

## OUTPUT:

<img width="957" height="675" alt="Screenshot 2026-11-30 211100" src="https://github.com/user-attachments/assets/006aea74-c1e3-4394-a583-8a9af77739a5" />


## RESULT: 
Thus, the 3D model is created from given isometric drawing.


