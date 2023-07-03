
# Overview

The simulator is composed of 5 main components:

- Menu bar
- 3D view
- Inspector / Tests
- Simulation options
- Timeline

![overview](res/img/Interface/overview.png)

# Menu bar
## Rendering performance/quality


The *preferences menu* has a few options to improve rendering performances:

- **Shadows**: toggle shadow rendering 
- **Antialiasing**: toggle antialiasing (MSAA 4x + FXAA)

<p align="center">
    <img src="res/img/Interface/preferences.png" alt="preferences"/>
</p>

## Toggle UI panels

Inactive drones and UI panels visibility can be toggled in the *view menu*.

<p align="center">
    <img src="res/img/Interface/view.png" alt="view"/>
</p>

# 3D view

The 3D view renders the simulation (drones, base, search team's target position) while providing tools and helpers to navigate and interact with the scene.


<p align="center">
    <img src="res/img/Interface/3d_view.png" alt="3d view"/>
</p>

## Toolbar

A toolbar is located in the upper-left corner:

- A selected tool is always bound to the *left mouse*
- A tool action is relative to the hovered **ground position** by the mouse cursor

💡 Right-clicking on the ground will deploy a new drone at the same height as the base deployment height (top of the search team's target beam).
### Moving the search team's target position

<p align="center">
    <img src="res/img/Interface/target.png" alt="target"/>
</p>

Sets the location of the search team's target position on the ground.

### Camera controls

<p align="center">
    (a)<img src="res/img/Interface/pan.png" alt="pan"/>&nbsp;
    (b)<img src="res/img/Interface/zoom.png" alt="zoom"/>&nbsp;
    (c)<img src="res/img/Interface/rotate.png" alt="rotate"/>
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

Visualization options are located in the upper-left corner:

- Toggle drone vision rendering
- Toggle top-down/perspective camera
- Reset camera

<p align="center">
    <img src="res/img/Interface/visuals.png" width="400px" alt="visualization and camera"/>&nbsp;
</p>

### Drone vision

<p align="center">
    (a)<img src="res/img/Interface/no_vision.png" width="400px" alt="no drone vision"/>&nbsp;
    (b)<img src="res/img/Interface/vision.png" width="400px" alt="drone vision"/>
</p>

Drone vision rendering disabled on image (a) vs enabled on image (b).

### Perspective / top-down camera

💡 Rotating the camera will automatically switch to the perspective camera.

<p align="center">
    (a)<img src="res/img/Interface/3d.png" width="400px" alt="perspective camera"/>&nbsp;
    (b)<img src="res/img/Interface/2d.png" width="400px" alt="top-down camera"/>
</p>

Perspective camera on image (a) vs top-down camera on image (b).

# Timeline

The timeline provides controls to pause, resume and reset the simulation. It also records simulation *frames*: a simulation step which provoked a system change compared to the previous step (ex: drone motion, drone state modification, ...).

Dragging the cursor in the timeline's frame widget allows you to step back/forward the simulation or directly jump back in time.

⚠️ Currently, it's impossible to *resume* or *play forward* the simulation from a past frame. The simulation will always start from the last recorded frame.

<p align="center">
    <img src="res/img/Interface/timeline.png" alt="timeline"/>
</p>

⚠️ Due to UI performance reasons, the timeline is disabled while a new frame is recorded as shown here:

<p align="center">
    <img src="res/img/Interface/timeline_down.png" width="400px" alt="timeline updating"/>
</p>

# Simulation options

<p align="center">
    <img src="res/img/Interface/sim_opt.png" alt="simulation options"/>
</p>

Here are a few options and actions for the simulator:

- *Kill Inactive*: remove inactive drones from the system
- *Graph display*: for each drone draw a link to its visible neighbors of lower id
- *Protocol*: switches to a different protocol (and tries to auto migrate drone states). See how you can add [your own protocol here](https://github.com/smallcluster/GDST/wiki/Adding-a-custom-protocol).
- *Movement time*: how much time a drone's movement animation takes. 

⚠️ Protocol switching **will reset the timeline**.

💡 Setting *Movement time* to *0ms* will disable animated motion (max speed).

⚠️ *Graph display* is currently only accurate for protocol *PReturnO2_final*.

⚠️ For now, the simulator is locked at a maximum of 60 steps/s because drones use the Godot's physics system to query their neighbors during a fixed physics update.

# Inspecting drone states

<p align="center">
    <img src="res/img/Interface/inspector.png" alt="inspector"/>
</p>

The left panel allows you to inspect the state of every drone for each frame of the simulation.

# Tests

All tests operations (saving and loading) happens in the specified folder given to the *Test directory path*.

<p align="center">
    <img src="res/img/Interface/test_path.png" alt="test directory path"/>
</p>

## Creation

<p align="center">
    <img src="res/img/Interface/test_saving.png" alt="test saving"/>
</p>

The bottom part of the test panel allows you to export the current frame as a test in the *Test directory path*. A test is written in a readable JSON format, see how you can [write tests manually here](https://github.com/smallcluster/GDST/wiki/Writing-tests-manually).

A test will register from the selected frame:

- The current protocol
- The search team's target position
- All drones states

💡 Checking *position relative to D* will format all coordinates with an expression string parametrized by the drone's maximum movement distance. See [write tests manually here](https://github.com/smallcluster/GDST/wiki/Writing-tests-manually).


## Loading

To load a test, simply use the right arrow next to its name.

<p align="center">
    <img src="res/img/Interface/test_loading.png" alt="test list"/>
</p>

💡 the list can be refreshed by clicking on the button next to the *Test directory path*.

# Exceptions handling

If a protocol raises an exception, the simulation stops and the current simulation step is discarded. An error message (a) is then shown in a popup window alongside the calculated drone state (b) that raised the exception:

<p align="center">
    (a)<img src="res/img/Interface/error_msg.png" width="250px" alt="error message"/>&nbsp;
    (b)<img src="res/img/Interface/error_state.png" width="250px" alt="failed drone state"/>
</p>

💡 This popup doesn't block inputs, which means you can still move the camera around, interact, ...

⚠️ Switching to another protocol or to a previous frame in the timeline will automatically close this popup.
