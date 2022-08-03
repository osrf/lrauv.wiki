The Gazebo Simulation uses [heightmaps](https://gazebosim.org/api/rendering/5.0/heightmap.html) to simulate the different types and shpes of terrain. [NetCDF](https://www.unidata.ucar.edu/software/netcdf/) files containing heightmap information can be loaded through using the configuration in the [SDFormat](http://sdformat.org/) XML file that contains the world. [The Portuguese ledge model](https://app.gazebosim.org/OpenRobotics/fuel/models/Portuguese%20Ledge) that can be found in the [Gazebo Fuel](https://app.gazebosim.org/dashboard) model database serves as an example on how to load the data through the XML file. We can load the model directly from `Gazebo Fuel` with a simple `<include>` in our `<world>` XML file:

```
<?xml version="1.0" ?>
<sdf version="1.9">
  <world name="portuguese_ledge">
    <include>
      <uri>
        https://fuel.gazebosim.org/1.0/OpenRobotics/models/Portuguese Ledge
      </uri>
    </include>
  </world>
</sdf>
```

This should show the Portuguese Ledge in the ignition gazebo GUI:

<p align="center">
  <img width="60%" src="https://user-images.githubusercontent.com/3855564/182604477-a24fd131-796d-47c8-a84d-3342742c5172.png" alt="Gazebo Sim Portuguese Ledge">
</p>

## Loading a different heightmap

The portugese ledge model can be downloaded from fuel. Thee process of loading a heightmap can be seen when looking at the `model.sdf` file content:

```
<?xml version="1.0" ?>
<sdf version="1.9">
    <!--
      This model itself only loads Tile1, but other models and worlds can
      directly refer to the other tiles.
    -->
    <model name="portuguese_ledge">
        <static>true</static>
        <link name="link">
            <collision name="collision">
                <geometry>
                    <heightmap>
                        <uri>meshes/PortugueseLedgeTile1_DecDeg.nc</uri>
                        <size>1000 1000 25.34</size>
                    </heightmap>
                </geometry>
            </collision>
            <visual name="visual">
                <geometry>
                    <heightmap>
                        <use_terrain_paging>true</use_terrain_paging>
                        <texture>
                            <diffuse>materials/textures/dirt_diffusespecular.png</diffuse>
                            <normal>materials/textures/flat_normal.png</normal>
                            <size>10</size>
                        </texture>
                        <uri>meshes/PortugueseLedgeTile1_DecDeg.nc</uri>
                        <size>1000 1000 25.34</size>
                    </heightmap>
                </geometry>
            </visual>
        </link>
    </model>
</sdf>
```

You can see there is a `<visual>` part and a `<collision>` part, this is to allow the user to load different files for collision and visual purposes (in order to improve performance usually models have a lower resolution collision mesh). On the `<collision>` side the following options are used: 
* `<uri>` Inidcates the file containing the NetCDF formated heightmap data.
* `<size>` Indicates size of the heightmap.

on the `<visual>` side the same plus some extra options are used:
* `<uri>` Inidcates the file containing the NetCDF formated heightmap data.
* `<size>` Indicates size of the heightmap.
* `<use_terrain_paging>` To tell the rendering engine to use terrain paging, a technique that loads 
* `<texture>` Allows to indicate the texture that the heightmap will use.


For more details on the SDF Specification you can find the [heightmap tag details here](http://sdformat.org/spec?ver=1.9&elem=geometry#geometry_heightmap).

## Create your own tiles
 
### Install the Generic Mapping Tool (GMT)

https://www.generic-mapping-tools.org

### Run the script

### Create the world

