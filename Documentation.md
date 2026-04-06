# Surface Aligner

A utility package intended to be used for easily aligning objects to surfaces both in the editor and at runtime. The utility aims to drastically decrease the time spent on level design, preventing developers from having to manually align every instance of an object to certain surfaces. The utility works for both **2D** and **3D** projects.

Within **Tethr** the utility will largely be used to align walkable enemies to the ground to ensure that visually they appear to be standing and walking on the ground even though they have no rigidbodies.

The utility is fully commented, therefore if you are still unsure about anything even after reading the documentation, you can check out the source code to get a deeper insight.


## Editor Use

The **Surface Aligner** features custom _**Project Settings**_, which you can access via the **Unity Editor** by going to **Edit** > **Project Settings** > **Surface Aligner**. 

<p align="center"><img width="1100" height="665" alt="Surface Aligner Project Settings" src="https://github.com/user-attachments/assets/48e7f347-a11f-4a33-a06f-985db499b8c5" /></p>

Here you will be able to customise various editor-side aspects of the utility such as the gizmo settings, as well as more importantly the **Surface Checks**, which allow you to define custom alignment rules per prefab, such as the direction you want the alignment check to occur in or what surfaces you want to check for, using a layer mask. 


### Functionalities

- A surface check is run in the editor whenever you drag an object in the scene that comes from one of the prefabs noted in the **Surface Checks**.
- As you drag the object around, gizmos are drawn, which show you the potential location that the object will align to upon releasing the object.

<p align="center"><img width="203" height="265" alt="Gizmo Visuals" src="https://github.com/user-attachments/assets/ef677bf2-5173-47e1-a9e3-30bd12b65596" /></p>

The **yellow** line in the image tells you how the object will be oriented when it is aligned to the surface.

- When you release your **LMB** after dragging, the object will be automatically aligned to the surface.

<p align="center"><img width="193" height="223" alt="Aligned Object" src="https://github.com/user-attachments/assets/47b073ed-8739-4e9f-b550-c74ffaf5fdcd" /></p>

- The utility also supports alignment and visualisation for multi object selections.

<p align="center"><img width="390" height="370" alt="Multi Object Selection" src="https://github.com/user-attachments/assets/75cb5abf-1872-4a50-b69b-41a34102b546" /></p>

- To circumvent automatic surface alignment on objects noted inside **Surface Checks**, you can either remove them from the list or move them manually via the **Transform** component.

- The editor-side functionalities are automatically disabled during play to give more freedom to developers when testing gameplay, allowing them to move any object freely as they wish. These functionalities are then automatically re-enabled upon exiting play mode.


## Runtime Use

The editor-side of the package already utilises transform extension methods for surface alignment, therefore if you want to perform surface alignment without relying on the editor, you can just call the extension methods in your own code. Make sure you include "**namespace Tethr.SurfaceAligner**" at the top of your file to gain access to the extension methods.


### Extension Methods

- **AlignToSurface** (3D) / **AlignToSurface2D** - Attempts to align the transform to the detected surface using the provided values.
- **GetSurfaceHit** (3D) / **GetSurfaceHit2D** - Attempts to get a valid surface hit via raycasting using the provided values.
- **AlignToGround** (3D) / **AlignToGround2D** - Helper methods that attempt to align the transform to the ground (downwards) using the provided values.