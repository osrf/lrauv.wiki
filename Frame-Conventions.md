The reference frame and conventions used in the LRAUV repository follow [those on Gazebo](https://gazebosim.org/api/sim/6/spherical_coordinates.html). Any data or info that is intended to be used with the LRAUV software needs to make sure to follow these frame conventions. Here we present a summary of those convention but for a full coverage it is encouraged to visit the [Gazebo Sim documentation](https://gazebosim.org/api/sim/6/index.html).

## Cartesian Coordinates

Simulation is always performed in Cartesian coordinates (good old XYZ). They correspond to a [local tangent plane](https://en.wikipedia.org/wiki/Local_tangent_plane_coordinates) at a given point on the planetary surface. By default, this plane follows the **ENU (East-North-Up) convention**, as shown on the image below:

<p align="center">
  <img width="40%" src="https://user-images.githubusercontent.com/1440739/156786820-f81d3871-2299-4c3d-a4c2-c1047a4e3b18.png" alt="Local Tangent Plane">
</p>

## Spherical Coordinates Support

There is support for the use of real world latitude and longitude coordinates in its simulations using the [WGS84](https://en.wikipedia.org/wiki/World_Geodetic_System#1984_version) geodetic system. In order to use spherical coordinates, Gazebo will project coordinates expressed in the WGS84 frame to Cartesian and back.

Users can define where the origin of the ENU coordinates sits on the surface of the planet in three different ways: through the SDF file, the GUI, or through an Gazebo Transport service call. [This tutorial](https://gazebosim.org/api/sim/6/spherical_coordinates.html) explains the steps needed for the different ways to do so.

Changing the world origin will only affect operations performed afterwards. For example, models already in the world will not be moved when the world origin's coordinates change.