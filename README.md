# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open Autodesk Fusion 360, create a new part design and click Create Sketch. Choose the front view plane to enter the sketch environment.
2. Select the Circle tool and draw a circle of diameter 220 mm with its centre at the origin.
3. Select the Rectangle tool and draw a centre rectangle of dimensions 120 mm × 120 mm, keeping its centre coincident with the origin.<img width="1920" height="880" alt="Screenshot (113)" src="https://github.com/user-attachments/assets/63d5d7c1-319b-4e60-b80e-e737dbaea44d" />

4. Select the Line tool and draw a horizontal line passing through the origin to divide the circle into two halves.
5. Select the Trim command from the Modify menu and remove the lower half of the circle and the unwanted portions of the rectangle to obtain the required arch-shaped profile.<img width="1920" height="886" alt="Screenshot (116)" src="https://github.com/user-attachments/assets/21eb0183-b049-483c-9758-0e8222e8ed18" />

6. Click Finish Sketch and select the closed arch profile. Choose Extrude from the Solid menu.
7. Enter an extrusion distance of 150 mm, select New Body and click OK to create the semicircular solid.<img width="1920" height="879" alt="Screenshot (117)" src="https://github.com/user-attachments/assets/e90af9e3-009b-4895-a066-748ced877970" />

8. Select the top curved face of the model and click Create Sketch. Select the Circle tool and draw a circle of diameter 20 mm at the centre.<img width="1920" height="883" alt="Screenshot (119)" src="https://github.com/user-attachments/assets/ba5e67bd-e3ce-41b8-9b4d-77fd3d59ab44" />

9. Click Finish Sketch, select the circular profile and choose Extrude. Select the Cut operation and enter a distance such that it creates the hole.<img width="1920" height="883" alt="Screenshot (120)" src="https://github.com/user-attachments/assets/cb690d35-0d61-4edb-b936-42d8ca92bfd5" />

10. Select Construct → Offset Plane and create a construction plane at the required position.<img width="1920" height="882" alt="Screenshot (121)" src="https://github.com/user-attachments/assets/c712ad20-32c7-40e9-941f-3f0aeabf9f75" />
<img width="1920" height="884" alt="Screenshot (132)" src="https://github.com/user-attachments/assets/55a0213f-a80c-4cac-acba-d37ce1f6f976" />


11. Select the newly created plane and click Create Sketch. Use the Rectangle tool to draw the side profile and apply a vertical dimension of 30 mm and a horizontal dimension of 120 mm.<img width="1920" height="882" alt="Screenshot (133)" src="https://github.com/user-attachments/assets/c7234b41-6681-40c8-ac3b-fab63b47667b" />

12. Complete the sketch and select the required profile to create the side extension. Choose Extrude, enter a distance of 150 mm and select New Body.<img width="1920" height="882" alt="Screenshot (139)" src="https://github.com/user-attachments/assets/9ff8e662-b142-4b7c-b29d-bd0999ab0e6c" />

13. Select Fillet from the Modify menu. Select the two outer edges of the extension and enter a radius of 60 mm.<img width="1920" height="879" alt="Screenshot (135)" src="https://github.com/user-attachments/assets/36373904-3e76-4f4a-a381-8b19d5b96dbd" />

14. Create a new sketch on the top face of the extension and draw a circular profile of diameter 40 mm for the mounting hole.
15. Click Finish Sketch, select the circular profile and choose Extrude. Select the Cut operation and enter a distance such that it creates a through hole.<img width="1920" height="888" alt="Screenshot (137)" src="https://github.com/user-attachments/assets/d8d5d1a1-9401-4cc2-a78d-e0e7f778d3e3" />

16. Select Create → Mirror from the Solid menu and set the Object Type to Bodies.
17. Select the newly created body as the object and choose the YZ plane as the mirror plane. Select New Body as the operation and click OK.<img width="1920" height="873" alt="Screenshot (141)" src="https://github.com/user-attachments/assets/61d69118-0ee7-45f3-8c4a-50d70bce482d" />

18. Check the completed model and ensure that both mounting extensions and their holes are properly aligned. Save the final design.
19. After saving the part design, create a new drawing from the File menu, add the necessary dimensions and views, and save it.
    
## RESULT:
<img width="1155" height="735" alt="Screenshot 2026-11-10 200108" src="https://github.com/user-attachments/assets/a92e9530-1b22-461b-8c64-cc909df20a81" />
<img width="1090" height="771" alt="Screenshot 2026-11-10 200316" src="https://github.com/user-attachments/assets/909b7048-c635-49b0-b6c9-ed98742e8825" />

## OUTPUT:
Thus, the given sketch has been created successfully.
