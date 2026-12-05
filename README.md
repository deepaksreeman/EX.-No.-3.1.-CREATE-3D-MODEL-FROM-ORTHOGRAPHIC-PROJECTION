# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE: 2-11-2026

## AIM:
To create a 3D model from the given isometric drawing using fusion 360 tool. 

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
STEP1.
- Open Autodesk Fusion 360 and create a New Part Design.
- Set the document units to millimetres (mm).
- Select Create Sketch and choose the Top (XY) plane.
<img width="632" height="482" alt="image" src="https://github.com/user-attachments/assets/fa2474cb-29b4-46a9-9a69-50da48ade4b5" />

STEP2.
- Select Create > Line from the dropdown menu.
- Draw a horizontal line of 52 mm from left to right.
- From its endpoint draw a vertical line of 40 mm upwards.
- Draw another horizontal line of 52 mm towards the left.

STEP3.
- Draw a vertical line of 11 mm downwards from the endpoint.
- Draw a horizontal line of 41 mm towards the right.
- From its endpoint draw a vertical line of 18 mm downwards.
- Continue with a horizontal line of 41 mm towards the left.

STEP4.
- Draw the final vertical line of 11 mm downwards.
- Make sure the polygon profile is properly connected.
- Click Finish Sketch to complete the drawing.

STEP5.
- Select Create > Extrude from the toolbar.
- Select the polygon profile that was created.
- Extrude the profile to a distance of 32 mm and click OK.
<img width="928" height="583" alt="image" src="https://github.com/user-attachments/assets/85e8ad15-87cf-46fe-b9dd-b9ed0ced3cc5" />

STEP6.
- Select the bottom rectangular profile of the model.
- Alternatively, choose the Right-side view using the ViewCube.
- Click Create Sketch to start a new sketch on the selected face.

STEP7.
- Find the centroid of the rectangular profile by hovering over its sides.
- Select Create > Circle > Center Diameter Circle.
- Draw a circle of diameter 18 mm at the centroid.
- Click Finish Sketch to complete the circle.

STEP8.
- Select Create > Extrude and choose the newly created circular profile.
- Extrude the circle downwards, away from the main profile.
- Set the extrusion distance to 32 mm and click OK.
<img width="955" height="736" alt="image" src="https://github.com/user-attachments/assets/68a04181-4212-41e5-8e55-60163819863d" />

STEP9.
- Select the Front view using the ViewCube.
- Select the rectangular portion of the initially created polygon profile.
- Click Create Sketch to start drawing on that surface.

STEP10.
- Select Create > Circle > Center Diameter Circle.
- Draw a circle of diameter 16 mm inside the rectangular portion.
- Use Sketch Dimension to set the distance between the circle centre and the right side as 36 mm.
- Click Finish Sketch to complete the drawing.

STEP11.
- Select Create > Extrude and choose the newly created circular profile.
- Set the extrusion distance to -30 mm.
- Change the operation to Cut and click OK.
- Select Modify > Fillet and round the four required edges with a radius of 16 mm.
<img width="1047" height="602" alt="image" src="https://github.com/user-attachments/assets/d9cdf1d3-701a-47a1-bb2f-550c9db165b8" />
<img width="1167" height="625" alt="image" src="https://github.com/user-attachments/assets/72014a11-5ad2-44b9-9a59-38bea6d9b6ea" />

STEP 12.
- Select Design > Drawing > From Design to generate the engineering drawing.
- Choose the required drawing standard, sheet size and orientation, then place the base and projected views.
- Add the isometric view and required dimensions including 52 mm, 40 mm, 36 mm, 32 mm, 18 mm, 11 mm, Ø16 mm, Ø18 mm and R16.
- Save the completed drawing.

## OUTPUT:
<img width="838" height="623" alt="image" src="https://github.com/user-attachments/assets/ecf5f1b3-3e9e-481b-8772-49ee0584b0f9" />
<img width="1271" height="825" alt="image" src="https://github.com/user-attachments/assets/51b81199-0ec5-495a-b92d-ae431cb1bac7" />

## RESULT:
Thus, 3D model is created from orthographic projection.
