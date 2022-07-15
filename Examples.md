# Test simulation in Ignition standalone (without MBARI integration)

This repo comes with an empty example world. To run this example world simply
source the colcon workspace and run:

```
. install/setup.bash
ign gazebo buoyant_tethys.sdf
```

Now, example commands can be sent to move some joints:
```
LRAUV_example_controller
```

In order to start the keyboard teoperation:
```
LRAUV_keyboard_teleop
```