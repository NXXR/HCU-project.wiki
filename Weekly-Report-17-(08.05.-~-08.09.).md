## Overview
- [CG Dataset Generation](#CG-Dataset-Generation)
- [CG Render Samples](#CG-Render-Samples)
- [Plans for Week 18](#Plans-for-Week-18)

## CG Dataset Generation
- updated rendering script with camera and light placement
    - Lights positioned every 3m along the corridor
    - Camera positioned in 2 areas:
![](https://nxxr.github.io/HCU-project/docs/notes/img/Blender_CamSpawnArea.png)
- Soft and sharp edges for intersections with 3 and 4 corridors:
![](https://nxxr.github.io/HCU-project/docs/notes/img/Blender_Schematic_Combined.png)
    - rotated randomly in 90° steps

## CG Render Samples
Corridor Samples
![](https://nxxr.github.io/HCU-project/docs/notes/img/Blender_RenderSample_Combined.png)
Intersection Samples

## Plans for Week 18
- if necessary improve CG quality by:
    - find and add ceiling textures (currently reusing floor textures)
    - add random variation to lighting
    - improving corridor detail/complexity
    - modeling light fixtures for lights
- start building the network