## Continuous Integration

Currently the Continuous Integration tests for the LRRAUV repository use docker to cover the following aspects:

* Dynamics: hydrodynamics and hydrostatics.
* Environments: curretns and surface winds.
* Missions: depth_vbs_mission, pitch_and_depth_mass_vbs_mission, pitch_mass_mission, yoyo_circle_mission
* Simulation: vehicle spawn and state.
* Vehicle: acoustic_comms, ahrs, battery, buoyancy, drop weight, dvl, elevator, mass_shifter, propeller, range bearing, rudder and sensors.

When testing the missions, the MBARI controller software from the latest pre-generated distributable docker image: [mbari/lrauv-ignition-sim:latest](https://hub.docker.com/r/mbari/lrauv-ignition-sim/tags) is used. Access to the code regarding the MBARI controller software is restricted by US laws of export control. For people with access, [here](https://bitbucket.org/mbari/lrauv-application/src/7b3b5fce1b0ad1af1734952adaf94f2a69193aec/docker_ignition/?at=feature%2F2021-02-12-ignition-sim) are instructions on setting it up from source and compiling.

