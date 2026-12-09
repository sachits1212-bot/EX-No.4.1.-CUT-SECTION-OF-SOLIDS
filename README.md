# EX No.4.1. CUT SECTION OF SOLIDS
## DATE:

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
Hardware Requirements:
  Processor (CPU): 64-bit x86-based processor
  Memory (RAM): Minimum 8 GB (16 GB or higher recommended)
  Graphics Card (GPU): Dedicated GPU with 1 GB VRAM minimum
  Disk Space: Approximately 8.5 GB of free storage space
  Input Devices: 3-button mouse with scroll wheel
Software Requirements:
  Operating System: Microsoft Windows 11 / 10 (64-bit) or macOS (12.0 Monterey or later)
  CAD Software: Autodesk Fusion 360 (Active License / Student Edition)
## PROCEDURE:
Step 1: Create the Base Flange Profile

1.Click on Create Sketch and select the XY Plane (Top Plane).
2.Draw the main centerline along the X-axis.
3.Draw a central circle of Diameter 50mm centered at the origin (O, 0)
4.Draw two circles of R15mm (Diameter 30 mm centered at (— 35, O) and (35, O) relative to the origin.
5.Draw two mounting hole circles of diameter12 mm centered at the same points (— 35, O) and (35, O).
6.Draw smooth tangent lines connecting the outer arc circles (R15) to the central cylinder profile (diameter 50 mm) on both top and bottom sides using the Line tool and applying Tangent Constraints.
7.Trim any unnecessary inner geometry using the Trim tool (T) to create a dean, closed outer boundary outline for the flange base
8.Click Finish Sketch

<img width="713" height="517" alt="Screenshot 2026-11-18 212705" src="https://github.com/user-attachments/assets/ced26a6b-abbe-4721-85d1-578ccaf32b36" />

Step 2: Extrude the Base Flange

1.Select the Extrude tool (E).
2.Select the base flange profile (excluding the two diameter 12 mm holes).
3.Enter Distance = 10mm in the upward direction.
4.Set Operation to New Body and click 0K.

<img width="367" height="462" alt="Screenshot 2026-11-18 212717" src="https://github.com/user-attachments/assets/9221ea7b-4a80-4fe8-b1e9-9a4b679b00a1" />

<img width="712" height="500" alt="Screenshot 2026-11-18 212729" src="https://github.com/user-attachments/assets/9e5f44bd-739c-4f95-98f8-b72da7d82003" />

Step 3: Create and Extrude the Central Boss Cylinder
1. Click Create Sketch and select the top nat face of the newly created base flange (or the XY Plane).
2. Draw a circle centered at the origin with Diameter = 50 mm.
3. CliCk FiniSh Sketch.
4. Select the Extrude tool (E).

<img width="258" height="297" alt="Screenshot 2026-11-18 212754" src="https://github.com/user-attachments/assets/b4fa4903-854a-4296-ae99-f56b080e2fe7" />

5. Select the 50 mm circular profile.
6. Set Distance = 18mm (giving a total height Of 28mm from the bottom face: 10mm + 18mm = 28mm).
7. Set Operation to Join and click 0K.

<img width="367" height="456" alt="Screenshot 2026-11-18 212813" src="https://github.com/user-attachments/assets/40b27942-dded-4b06-9a0f-5236fa319b9e" />

<img width="717" height="571" alt="Screenshot 2026-11-18 212827" src="https://github.com/user-attachments/assets/fdee08bc-d6e5-416c-9a55-96c8c8416516" />

Step 5: Create the Stepped Counterbore Hole

1.Select the Extrude tool again, select the inner annular region profile (between diameter 30 mm and diameter 20 mm), set the distance upward to 22mm ( 28mm total height minus the 6mm counterbore depth), set the operation to Join, and click 0K.

<img width="717" height="571" alt="Screenshot 2026-11-18 212827" src="https://github.com/user-attachments/assets/7040676f-d11d-428f-b859-e85f4f81bc02" />

<img width="712" height="517" alt="Screenshot 2026-11-18 212858" src="https://github.com/user-attachments/assets/e8ee1c2c-76ae-4569-8824-255c5ab3ed54" />

Step 6: Create the Side Cross Hole (Diameter = 6 mm)

1.Construct an offset plane or select an orthogonal construction plane (XZ Plane or YZ Plane) passing through the center of the cylinder.
2.Click Create Sketch on that plane.
3.Draw a circle with Diameter = 6 mm.
4.Dimension its position:
  Vertical distance: 12mm down from the top face (or 16mm up from the bottom base line).
  Align the center vertically with the central axis.

<img width="710" height="442" alt="Screenshot 2026-11-18 212912" src="https://github.com/user-attachments/assets/cf244375-eaad-4898-951c-d2ab7eef65c6" />

5.Click Finish Sketch
6.Select the Extrude Tool (E).
7.Select the diameter = 6 mm circle profile.
8.Set Direction to One Side (extruding towards the inner cavity) or Symmetric/Through Wall.
9.Set Operation to Cut and click 0K.

<img width="372" height="515" alt="Screenshot 2026-11-18 212926" src="https://github.com/user-attachments/assets/23aff51c-86f4-44dc-b573-265962924ca9" />


<img width="722" height="495" alt="Screenshot 2026-11-18 212935" src="https://github.com/user-attachments/assets/77ed4332-9e30-4fae-a6b3-10e13e3663b4" />

Step 7: Inspect Internal Features via Section Analysis:

1. Go to the top application menu bar, click on Inspect, and select Section Analysis.
2. Choose an orthogonal construction plane (such as the XZ or YZ plane) passing through the center origin of the model.

<img width="383" height="190" alt="Screenshot 2026-11-18 212946" src="https://github.com/user-attachments/assets/52c5a01e-a519-47db-ae29-8fdd1f6d37c5" />

3. Set the offset distance to Omm to cut the Object in half vertically along the centerline, and click 0K to dynamically inspect internal features like thestepped counterbore, through-hole, and side lubrication hole.

<img width="372" height="410" alt="Screenshot 2026-11-18 212955" src="https://github.com/user-attachments/assets/a9957f87-f6d8-44e2-983d-ee834632048e" />

<img width="722" height="322" alt="Screenshot 2026-11-18 213014" src="https://github.com/user-attachments/assets/73f339d5-dbf9-4827-9e60-11d19df57a6c" />

## OUTPUT:

<img width="712" height="580" alt="Screenshot 2026-11-18 213207" src="https://github.com/user-attachments/assets/9c58a0e9-bf72-4bed-951c-1763983266e6" />

<img width="987" height="701" alt="Screenshot 2026-11-18 204815" src="https://github.com/user-attachments/assets/66651546-5684-4a6f-8e6c-926eb4c11f58" />

## RESULT:

Thus, the cut section for solid model is created.

