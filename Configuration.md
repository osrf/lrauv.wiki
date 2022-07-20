### Multiple vehicles

Each instance of `bin/LRAUV` is tied to a single vehicle. In order to work
with multiple vehicles, multiple instances of `bin/LRAUV` must be spun up.

The first vehicle spun up will be placed at the origin of the world, and
the latitude / longitude of the world's origin will be set to coincide with it.
Subsequent vehicles will be spawned at positions relative to the initial one,
according to their latitude / longitude.

Information about the vehicle is hardcoded on the `lrauv-application` code,
within the `Config` folder. Here's a recommended setup assuming that you have
`lrauv-application` cloned under `~/lrauv_ws/src`:

1. Copy the `lrauv-application` folder for each robot to be spawned:

    ```
    cp -r ~/lrauv_ws/src/lrauv-application ~/lrauv_ws/src/lrauv-application-2
    cp -r ~/lrauv_ws/src/lrauv-application ~/lrauv_ws/src/lrauv-application-3
    ...
    ```

1. Edit the vehicle name (in `Config/vehicle.cfg`) and initial location (in
   `Config/workSite.cfg`) for each instance. For example:

    ```diff
    --- lrauv-application/Config/vehicle.cfg        2021-09-27 16:17:09.816305451 -0700
    +++ lrauv-application-2/Config/vehicle.cfg      2021-09-29 14:53:57.480185748 -0700
    @@ -10,7 +10,7 @@
     ////////////////////////////////////////////////////////////////////

     //   Vehicle.name            = "Tethys";
    -   Vehicle.name            = "tethys";  // Use name to match Ignition default SDF
    +   Vehicle.name            = "daphne";  // Use name to match Ignition default SDF
        Vehicle.id              = 0 enum;
        Vehicle.kmlColor        = "ff0055ff"; // 4 hex bytes indicating alpha, blue, green, and red
                                            // In this case, orange.
    --- lrauv-application/Config/workSite.cfg       2021-09-27 14:16:43.622409403 -0700
    +++ lrauv-application-2/Config/workSite.cfg     2021-09-29 14:53:06.887476472 -0700
    @@ -14,8 +14,8 @@
     //  initLat        =   36.806966 arcdeg; // Initial latitude
     //  initLon        = -121.824326 arcdeg; // Initial longitude
     // initial position same as for regression tests
    -  initLat       =   36.8034 arcdeg; // Initial latitude
    -  initLon       = -121.8222 arcdeg; // Initial longitude
    +  initLat       =   36.8033 arcdeg; // Initial latitude
    +  initLon       = -121.8223 arcdeg; // Initial longitude

       startupScript = "Missions/Startup.xml";  // Mission to run on power-up
       defaultScript = "Missions/Default.xml";  // Mission to run when no other mission is running.
    ```

To run simulation, use the empty environment, and start vehicles in order,
for example:

1. `ign gazebo empty_environment.sdf -v 4`
1. `~/lrauv_ws/src/lrauv-application/bin/LRAUV`
1. `~/lrauv_ws/src/lrauv-application-2/bin/LRAUV`
1. Start more `bin/LRAUV` as needed

## Levels

Some worlds support [levels](https://ignitionrobotics.org/api/gazebo/6.7/levels.html).
Levels are turned off by default, which means that all heightmap tiles will
be loaded at all times. When levels are enabled, only the tiles containing
vehicles (performers) spawned with `WorldCommPlugin` with an
[lrauv_init](https://github.com/osrf/lrauv/blob/main/lrauv_ignition_plugins/proto/lrauv_init.proto)
message will be loaded.

For example, loading without levels:

`ign gazebo -v 4 portuguese_ledge.sdf`

<p align="center">
  <img width="70%" src="https://user-images.githubusercontent.com/5751272/159629754-9206a9fe-eeed-4afc-a516-5c25a9fbdaf6.png" alt="Portuguese Ledge no levels">
</p>

And with levels:

`ign gazebo -v 4 portuguese_ledge.sdf --levels`

<p align="center">
  <img width="70%" src="https://user-images.githubusercontent.com/5751272/159813230-809d1cad-b3f5-457a-af19-3752bec0710f.gif" alt="Portuguese Ledge levels">
</p>

### Troubleshoot

After issuing control commands, for example, rudder and thrust, if you then
notice that the vehicle gets some commands by itself, such as a non-zero
elevator angle, this is because a preloaded mission is being loaded, and you
need to wait to issue the control commands after it is done loading.
Make sure to use
```
quick on
```
to let the system finish loading, before issuing control commands.

#### Unserializing and plotting values

On the MBARI Main Vehicle Application side, all values during the run are
stored to disk.
They can be retrieved after the run and plotted for debugging purposes:

1. Install dependencies

```
$ pip3 install matplotlib numpy
```

2. Compile the prerquesities

Compile the `unserialized` target if you haven't done so:
```
cd ~/lrauv_ws/src/lrauv-application
make unserialize
```

3. Use it
Every time a mission is run in the LRAUV application, it generates
some log files in `lrauv-application/Logs/`. For example, run a mission:

```
$ bin/LRAUV
> run RegressionTests/IgnitionTests/testYoYoCircle.xml
```

* Now generate the CSV


    Use a script to unserialize the relevant variables and output a csv file:

    ```
    ./unserialize_for_plotting.sh
    ```

    By default, it unserializes `lrauv-application/Logs/latest` directory, which
    is a symbolic link to the log directory from the last run. The output goes
    to `./missions/tmp/tmp.csv`.

    To specify a different input log directory and a different output directory,
    you can pass in the specific log directory under `lrauv-application/Logs/`
    and the mission name, like so:

    ```
    ./unserialize_for_plotting.sh 20210811T002224 testYoYoCircle
    ```

    The unserialized output will go to `./missions/<missionName>`.

    See more information on the top of `unserialize_for_plotting.sh`.

* Generate the plots

    Run a script to plot the relevant variables in appropriate subplots:

    ```
    python3 plot_missions.py <mission_name> <tmp>
    ```

    Where `<mission_name>` is the name of the mission, and `<tmp>` is the `tmp`
    string, which if present, will plot values from `missions/tmp/tmp.csv`.

    See more information on the top of `unserialize_for_plotting.sh`.

## Science data

Science data can be read from a csv file with the following recognized field
names in the first line of the file:
```
elapsed_time_second
latitude_degree
longitude_degree
depth_meter
sea_water_temperature_degC
sea_water_salinity_psu
mass_concentration_of_chlorophyll_in_sea_water_ugram_per_liter
eastward_sea_water_velocity_meter_per_sec
northward_sea_water_velocity_meter_per_sec
```