# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE: 23.11.26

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

step-1
- Open Autodesk Fusion 360 and create a new hybrid design.
- Set the document units to millimetres (mm).
step-2
- Click Create Sketch and select the top view (X-Y plane).
- Go to Create -> Rectangle -> 2-Point Rectangle and draw a rectangle of 49 mm height and 47 mm width.
- Draw two squares of 6 mm side at the bottom-left and bottom-right corners.
<img width="751" height="572" alt="image" src="https://github.com/user-attachments/assets/c4a96104-3378-4bf2-a0fa-38d680050a57" />

step-3
- Click Finish Sketch and select Create -> Extrude.
- Select the rectangular profile, leaving out the two small squares, and extrude it by 6 mm.
- Set the operation to New Component and click OK.
<img width="661" height="562" alt="image" src="https://github.com/user-attachments/assets/b0205af2-1b9d-4827-93ae-63122269cbe1" />

step-4
- Click Create Sketch and select the front view (X-Z plane).
- Draw a rectangle of 46 mm height and 6 mm width.
- Finish Sketch, extrude it by 6 mm and set the operation to New Component.
<img width="812" height="613" alt="image" src="https://github.com/user-attachments/assets/1ffdf9ff-94ac-4b2c-a57a-c01d2a354660" />

step-5
- Select the leg component in the Browser tree and press Ctrl+C followed by Ctrl+V.
- Create copies of the leg for all four corners of the base.
- Use Assemble -> Joint to attach the legs to the base.
<img width="625" height="657" alt="image" src="https://github.com/user-attachments/assets/98186837-32a6-483c-a544-82b65de41b8d" />

step-6
- Select the top face of each leg and the corresponding corner square.
- Adjust the legs along the X, Y or Z direction so they fit the base exactly.
- Set the motion type to Rigid and complete the joints.
<img width="637" height="655" alt="image" src="https://github.com/user-attachments/assets/296a8291-aacc-45c7-b774-b85c677e8e76" />

step-7
- Click Create Sketch and select the front view.
- Draw a rectangle of 46 mm height and 6 mm width.
- From the top-right corner, draw a line of 56 mm at an angle of 70° with the horizontal.
step-8
- Draw a perpendicular horizontal line of 6 mm and close the shape to form a 56 × 6 mm rectangle.
- Finish Sketch and extrude the profile by 6 mm, setting the operation to New Component.
- Copy the component using Ctrl+C and Ctrl+V, then use Joint to attach the copies to the base.
<img width="766" height="503" alt="image" src="https://github.com/user-attachments/assets/5872319a-96a3-4b1a-9818-4663428eb6e7" />

step-9
- Choose Modify -> Fillet and select the outer top edges of the newly joined component.
- Apply a fillet radius of 2 mm to the outer edges.
- Apply a fillet radius of 3 mm to the inner edge.
<img width="755" height="470" alt="image" src="https://github.com/user-attachments/assets/3dd72f11-a663-4fd6-98ba-6d77bc671f6c" />

step-10
- Click Create Sketch and draw a rectangle of 4 mm height and 35 mm width.
- Finish Sketch, extrude it by 4 mm and set the operation to New Component.
- Select the component in the Browser and press Ctrl+C and Ctrl+V to create a copy.
<img width="642" height="465" alt="image" src="https://github.com/user-attachments/assets/8cd403be-4a96-425c-ba56-2766f331db5b" />

step-11
- Select the side face between the extending parts of the chair and click Create Sketch. Draw a 20 mm line upwards along the extension, followed by a perpendicular line at a distance of 1 mm. Draw a square of 4 mm at its endpoint.
<img width="291" height="465" alt="image" src="https://github.com/user-attachments/assets/954487c7-5716-452b-bbd5-1c20a6c5a12f" />

- Finish Sketch and use Assemble -> Joint to attach the 35 × 4 mm component to the square. On the same side face, draw a 16 mm line from the nearest horizontal line, followed by a perpendicular 1 mm line and a 4 mm square. Use Assemble → Joint to attach the remaining piece.
- Save the completed 3D model. Generate an engineering drawing using Design → Drawing → From Design. Choose A4 landscape, place the base, projected front, top and side views, and an isometric view. Add dimensions and annotations, then save the drawing.


## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:
<img width="2620" height="1580" alt="Screenshot (73)" src="https://github.com/user-attachments/assets/61850762-96db-4081-83b6-e5cc1d5e55bd" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
