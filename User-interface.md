
# Overview

![](res/img/Interface/overview.png)

The simulator is composed of 4 main components:

- Menu bar
- 3D view
- Inspector / Tests
- Simulation options
- Timeline

# Menu bar
## Rendering performance/quality

<p align="center">
    <img src="res/img/Interface/preferences.png"/>
</p>

The *preferences menu* has a few options to improve rendering performances:

- **Shadows**: toggle shadow rendering 
- **Antialiasing**: toggle antialiasing (MSAA 4x + FXAA)

## Toggle UI panels

<p align="center">
    <img src="res/img/Interface/view.png"/>
</p>

Inactive drones and UI panels visibility can be toggled in the *view menu*.

# 3D view

<p align="center">
    <img src="res/img/Interface/3d_view.png"/>
</p>

The 3D view renders the simulation (drones, base, search team's target position) while providing tools and helpers to navigate and interact with the scene.

## Toolbar

A toolbar is located in the upper-left corner:

- A selected tool is always bound to the *left mouse*
- A tool action is relative to the hovered **ground position** by the mouse cursor

### Moving the search team's target position

<p align="center">
    <img src="res/img/Interface/target.png"/>
</p>

Sets the location of the search team's target position on the ground.

### Camera controls

<p align="center">
    (a)<img src="res/img/Interface/pan.png"/>&nbsp;
    (b)<img src="res/img/Interface/zoom.png"/>&nbsp;
    (c)<img src="res/img/Interface/rotate.png"/>
</p>

Some tools are provided to control the camera:

- View panning (a)
- Zoom in/out (b)
- Rotate camera (c)

Navigation tools are also mapped to keyboard + mouse combos:

- *Middle mouse*: rotate view
- *Middle mouse + shift*: pan view
- *Scroll wheel*: zoom in/out

## Visualizations

<p align="center">
    <img src="res/img/Interface/visuals.png" width="400px"/>&nbsp;
</p>

Visualization options are located in the upper-left corner:

- Toggle drone vision rendering
- Toggle top-down/perspective camera
- Reset camera

### Drone vision

<p align="center">
    (a)<img src="res/img/Interface/no_vision.png" width="400px"/>&nbsp;
    (b)<img src="res/img/Interface/vision.png" width="400px"/>
</p>

Drone vision rendering disabled on image (a) vs enabled on image (b).

### Perspective / top-down camera

<p align="center">
    <img src="res/img/Interface/3d.png" width="400px"/>&nbsp;
    <img src="res/img/Interface/2d.png" width="400px"/>
</p>

Perspective camera on image (a) vs top-down camera on image (b).

💡 Rotating the camera will automatically switch to the perspective camera.

# Timeline
# Simulation options

## Switching protocols

# Inspecting drone states

# Saving and loading tests

# Exceptions handling