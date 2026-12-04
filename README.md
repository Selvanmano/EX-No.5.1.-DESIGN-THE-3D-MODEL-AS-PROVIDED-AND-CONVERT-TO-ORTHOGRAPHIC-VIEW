# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE: 12.11.26

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

STEP 1: Sketching the base 
Select Top View and click Create Sketch.
<img width="465" height="326" alt="image" src="https://github.com/user-attachments/assets/c3e70e9b-81eb-4807-add0-8f7e0edef987" />
STEP 2: Open Create, select Slot, choose Center to Center Slot, and draw the base 
outline with a radius of 38 mm and a horizontal length of 100 mm.
<img width="391" height="773" alt="image" src="https://github.com/user-attachments/assets/4fd9808d-c449-4311-abc3-a2feb41f3bca" />
<img width="807" height="447" alt="image" src="https://github.com/user-attachments/assets/76fe7e09-7526-4d2e-bcaa-259c83c5f0aa" />
Click "FINISH SKETCH".
<img width="270" height="142" alt="image" src="https://github.com/user-attachments/assets/c4f0cfbb-7fcc-4702-b769-6bfb090a3892" />
Open Create and select Extrude. Extrude the base outline by 15 mm, with Operation 
set to New Body, Direction to One Side, and Start to Profile Plane.
<img width="327" height="398" alt="image" src="https://github.com/user-attachments/assets/1403487c-2b4e-40bf-8bee-cb45f2a73735" />
STEP 2: Sketching the base flange 
Open Create, select Create Sketch, and choose the top plane of the extruded base.
<img width="277" height="417" alt="image" src="https://github.com/user-attachments/assets/c9283465-d115-4a2f-a886-63266f054536" />
Open Create, select Center Diameter Circle, and draw a central circle of 55 mm 
diameter and two circles of 12 mm radius on the extreme sides of the central circle.
<img width="791" height="448" alt="image" src="https://github.com/user-attachments/assets/869d38b6-6032-4f7c-a137-29c64b9d76f0" />
Open Create, select Line, and draw lines joining the circles. Then open Constraint, 
choose Tangent, and apply it between the lines and circles to form the outer sketch of 
the flange.
<img width="358" height="456" alt="image" src="https://github.com/user-attachments/assets/330f7183-b92a-42af-bfc5-a715f2c8ef8e" />
<img width="558" height="305" alt="image" src="https://github.com/user-attachments/assets/474b3b58-9452-49db-ba9d-0b6185b6e49f" />
Open Create and select Extrude, then choose the flange sketch on its plane. Extrude 
the flange by 40 mm, with Operation set to Join, Direction to One Side, and Start to 
Profile Plane. 
<img width="292" height="365" alt="image" src="https://github.com/user-attachments/assets/37c563b6-eb76-4688-beab-a3328640d600" />
STEP 3: Sketching flange 2 
Open Create, select Create Sketch, and choose the Bottom view. Draw a central circle 
of 55 mm diameter and two extreme circles of 10 mm radius. Draw lines joining the 
circles to form the flange outline, then open Constraint and apply Tangent.
<img width="308" height="412" alt="image" src="https://github.com/user-attachments/assets/0caaabea-f2b7-4b38-871d-679ae18c9394" />
<img width="782" height="455" alt="image" src="https://github.com/user-attachments/assets/0fd5d008-13f9-42c2-a267-19556e67a09a" />
Open Create and select Extrude. Extrude the flange by 25 mm, with Operation set to 
Join, Direction to One Side, and Start to Profile Plane.
<img width="452" height="573" alt="image" src="https://github.com/user-attachments/assets/76e0ecb8-fa42-47af-82ff-1050c8aa979c" />
Open Create and select Extrude, then cut the central cylindrical part 30 mm downward, 
with Operation set to Cut, Direction to One Side, and Start to Profile Plane.
<img width="242" height="336" alt="image" src="https://github.com/user-attachments/assets/278fde89-cbb5-4ef2-bc2a-20e97719e1a0" />
STEP 4: Sketching the central cylindrical structure 
Open Create, select Create Sketch, and choose the top plane surface of the flange. 
Open Create again, select Center Diameter Circle, and draw circles of 55 mm diameter, 
46 mm diameter and 40 mm diameter. 
I changed "R46, R40" to diameters, because your drawing shows 55, 46 and 40 as 
diameter dimensions. If your original procedure really says radius, tell me and I'll 
change it back.
<img width="757" height="412" alt="image" src="https://github.com/user-attachments/assets/b7ae7730-f1ce-499e-b55d-6e0acff74a6f" />
<img width="500" height="437" alt="image" src="https://github.com/user-attachments/assets/2505a78c-d3f2-4981-a1fb-1a3f63d2bbb5" />
Open Create and select Extrude. Extrude the circles by 10 mm, with Operation set to 
Join, Direction to One Side, and Start to Profile Plane.
<img width="287" height="352" alt="image" src="https://github.com/user-attachments/assets/1dce34c1-219b-47f0-818f-8dec06e89b71" />
STEP 5: Creating the slope on the upper circular surface 
Open Modify, select Chamfer, and choose the upper circular surface. Set Type to 
Distance and Angle, Corner Type to Chamfer, Angle to 30°, and Distance to 3 mm.
<img width="483" height="425" alt="image" src="https://github.com/user-attachments/assets/65987f90-b927-4a70-884e-388d09e9157a" />
Step 6: Sketching the middle structure inside the cylindrical structure 
• Select 'CONSTRUCT' choose 'Offset Plane', set Distance = 30 mm,Extent = Distance 
<img width="287" height="292" alt="image" src="https://github.com/user-attachments/assets/fdc7b17d-8b73-4efc-8d2f-cb7c1df7f32a" />
Open Create, select Center Diameter Circle, and draw circles of 20 mm diameter and 
10 mm diameter from the center point.
<img width="770" height="438" alt="image" src="https://github.com/user-attachments/assets/99a0431e-2b05-4c3f-8d2b-24e86afc8759" />
Open Create and select Extrude. Extrude the circular ring plane by 20 mm, with 
Operation set to Join, Direction to One Side, and Start to Profile Plane.
<img width="342" height="400" alt="image" src="https://github.com/user-attachments/assets/096ab0ac-21d1-431f-b91f-a3ca5447a0aa" />
TO construct the circular pattern given, select " CREATE " ,choose " Center Diameter 
Circle " , draw the circles Of diameter = 40 mm and diameter = 20 mm from the center 
point 
<img width="613" height="325" alt="image" src="https://github.com/user-attachments/assets/28922f0c-39ff-42a3-8b28-a86010a25443" />
Draw a single rectangular fan wing structure and using 'Circular Pattern' from 'CREATE' 
and set Distribution = Full, Quantity = 4 
<img width="350" height="305" alt="image" src="https://github.com/user-attachments/assets/4364b5cb-8718-4837-ba1a-dea7d3a35eb3" />
Create and select Extrude. Extrude the circular fan wing plane by 15 mm, with 
Operation set to Join, Direction to One Side, and Start to Profile Plane. 
"Fan wing plane" is how it appeared in your text. If it should say "flange", let me know 
and I'll change it.
<img width="347" height="438" alt="image" src="https://github.com/user-attachments/assets/a29b1de3-7cad-4078-961a-6971a39e58ba" />
Step 7: Sketching the side slopes 
• Select "Create sketch" from "CREATE" , select top surface of base plane. • Select 
"Line" from "CREATE", draw the rectangular bottom base on both sides of height = 8 mm.
<img width="458" height="583" alt="image" src="https://github.com/user-attachments/assets/54ded9bc-f5bd-4020-a994-b4d228efa5f5" />
Modify and select Chamfer, then set Type to Two Distances and Corner Type to Chamfer.
<img width="528" height="446" alt="image" src="https://github.com/user-attachments/assets/020caf38-481f-4f6f-bab1-03d610bc1f64" />
STEP 8: Sketching the bottom rectangular space 
Create, select Create Sketch, and choose the bottom surface of the base plane. Open 
Create again, select Center Rectangle, and draw a rectangle 110 mm long and 55 mm high.
<img width="763" height="338" alt="image" src="https://github.com/user-attachments/assets/54c154b9-dcf4-4c4c-97a6-8b365a6212c6" />
Create and select Extrude, then cut the cylindrical part 3 mm downward, with Operation 
set to Cut, Direction to One Side, and Start to Profile Plane.
<img width="322" height="437" alt="image" src="https://github.com/user-attachments/assets/7cedcf8d-3ac2-4e53-98bc-5a430377ee28" />
STEP 9: Creating curved corners and edges 
Modify and select Fillet. Set Distance to 2 mm, Tangency Weight to 1.00, and Corner 
Type to Rolling Ball.
<img width="763" height="655" alt="image" src="https://github.com/user-attachments/assets/9a6972d8-8ead-4d30-a597-740f28a71cda" />

##output:
<img width="817" height="598" alt="image" src="https://github.com/user-attachments/assets/10299a6e-4d30-49ca-a8fa-11ad5836c622" />

## RESULT:
Thus, the given 3D model is converted into orthographic view.


