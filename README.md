# EX No.5.2.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE:

## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
### A. Create the 3D model

#### Step 1: Start a design

1. Open Autodesk Fusion 360 and sign in if prompted.
2. From the **File** menu, choose **New Design**.
3. Save the design with a clear name using **File > Save**. Choose the project or folder where the exercise should be stored.

#### Step 2: Review the reference figure

1. Study the supplied isometric or pictorial view before drawing.
2. Identify the overall length, width, and height, along with steps, slots, holes, curves, and other features.
3. Decide which flat face is the most useful starting plane. Use the dimensions shown in the reference; do not estimate dimensions that are provided.

#### Step 3: Start the base sketch

1. In the **Design** workspace, select **Create Sketch**.
2. Choose the plane that matches the intended starting face, such as the XY plane for a footprint sketch.
3. Use the appropriate sketch tools—such as **Line**, **Rectangle**, **Circle**, or **Arc**—to draw the outline shown in the reference.
4. Add the internal edges or profiles needed for steps, cut-outs, and openings. Use **Trim** to remove unwanted portions and **Extend** if an edge needs to meet another edge.
5. Apply dimensions with **Sketch Dimension** and add geometric constraints where useful. Make sure the profile is closed; open gaps can prevent a solid from being created.
6. Check that the sketch matches the reference, then choose **Finish Sketch**.

#### Step 4: Form the main solid

1. Select the closed profile for the main body.
2. Choose **Create > Extrude** (or press **E**).
3. Enter the required extrusion distance from the reference, check the direction, and set the operation to **New Body** when creating the first solid.
4. Confirm the feature. Orbit the model to check that the body has the expected thickness and orientation.

#### Step 5: Add remaining raised or recessed features

1. Select the planar face where the next feature belongs and choose **Create Sketch**.
2. Draw the feature outline, positioning it relative to existing edges and applying the dimensions from the reference.
3. Finish the sketch, select the intended profile, and use **Extrude** again.
4. Choose **Join** for a raised feature that connects to the body, or **Cut** for a pocket, slot, or hole. Enter the specified depth or height and confirm.
5. Repeat this sketch-and-feature process for each remaining step, boss, recess, or opening in the supplied model.
6. Use **Fillet** or **Chamfer** only where those details appear in the reference, and enter the specified size.

#### Step 6: Inspect and save the model

1. Orbit the model and compare it with the reference from the front, top, and side.
2. Check overall proportions, feature locations, and visible openings. Correct the sketch or feature if anything is misplaced.
3. Save the design with **Ctrl+S**.

### B. Create the orthographic drawing

#### Step 7: Create a drawing from the model

1. With the design saved, choose **File > New Drawing > From Design**. In versions that show a workspace switcher, open the **Drawing** workspace and create a drawing from the current design.
2. Select the desired sheet standard and size, units, and projection angle. Use the projection convention required by the exercise or instructor.
3. Confirm to open the drawing sheet.

#### Step 8: Place the base view

1. In the drawing workspace, start **Base View** if it is not already active.
2. Select the 3D model as the source and choose a front-facing orientation that clearly shows the main shape.
3. Set the drawing scale so the view fits on the sheet while remaining legible.
4. Move the preview to the desired location and click to place the base view.

#### Step 9: Project the other views

1. Choose **Projected View** and select the placed base view.
2. Move the cursor above, below, or beside the base view to preview the top, bottom, or side view.
3. Place the views needed to show the object clearly—normally front, top, and one side view. Keep them aligned with the base view according to the selected projection convention.
4. Press **Enter** or finish the projected-view command when all required views are placed.
5. Add an isometric drawing view only if the assignment asks for one; it helps identify the object but is not an orthographic view.

#### Step 10: Check the drawing

1. Confirm that each projected view is aligned and placed on the correct side of the front view for the chosen projection angle.
2. Check that hidden edges and visible edges are represented clearly and that no views overlap.
3. Add dimensions, center marks, or notes required by the assignment using the drawing annotation tools. Use the model's specified dimensions and avoid duplicating dimensions unnecessarily.
4. Adjust the view scale or sheet layout if any view or annotation is clipped.

#### Step 11: Save and export

1. Save the Fusion 360 design and drawing.
2. If a file is required for submission, use the drawing workspace's **Output** or **Export** command to create a PDF or other requested format.
3. Open the exported file and check that the views and annotations are readable and complete.

## INPUT
![image](https://user-images.githubusercontent.com/113594316/199412055-fa1f658d-65f4-42c2-9c3c-78c93512e905.png)

## OUTPUT
<img width="1245" height="777" alt="Screenshot 2026-11-06 082424" src="https://github.com/user-attachments/assets/2f2fa892-a9e3-438e-8379-25e1b61e98df" />


## RESULT:
Thus, the given 3D model is converted into orthographic view.
