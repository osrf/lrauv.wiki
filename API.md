



## Topics

| Plugin/Entity responsible | Topic | Message | Usage |
| ----------- | ----------- | ----------- | ----------- | 
| [[Acoustic Comms Plugin\|Architectural-Overview#acoustic-comms-pugin]] | `/comms/internal` | [lrauv_ignition_plugins::msgs:: LRAUVInternalComms](Message-definitions#lrauvinternalcomms) | Default topic on which to send and listen for internal packets. A prefix can be set through conifiguration.|
| [[Acoustic Comms Plugin\|Architectural-Overview#acoustic-comms-pugin]]  | `/comms/external/<address>/rx` | [lrauv_ignition_plugins::msgs:: LRAUVAcousticMessage](Message-definitions#lrauvacousticmessage) |Topic on which this plugin will publish received messages. |
| [[Acoustic Comms Plugin\|Architectural-Overview#acoustic-comms-pugin]]  | `/comms/external/<address>/tx` | [lrauv_ignition_plugins::msgs:: LRAUVAcousticMessage](Message-definitions#lrauvacousticmessage) |This is where the plugin receives the data. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] | `/chlorophyll` | [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for chlorophyll based on data loaded through `csv`. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] | `/temperature` | [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for temperature based on data loaded through `csv`. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] | `/salinity` | [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for salinity based on data loaded through `csv`. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] | `/current` | [gz::msgs::Vector3d](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Vector3d.html) | Sensor readings for current based on data loaded through `csv`. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] |`/science_data`| [gz::msgs::PointCloudPacked](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1PointCloudPacked.html) | Topic to publish the science data point cloud.|
| [Linear Battery Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1LinearBatteryPlugin.html#details) |`/model/tethys/battery/linear_battery/state`| [gz::msgs.BatteryState](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1BatteryState.html) | State of the linear battery. This plugin may publish other topics if enabled through the SDF configuration. |
|[Buoyancy Engine](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1BuoyancyEnginePlugin.html#details) |`/model/tethys/buoyancy_engine`|[gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Subscribes to this topic. This is the set point for the engine. Defaults to /buoyancy_engine if no `<namespace>` was defined. |
| [Buoyancy Engine](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1BuoyancyEnginePlugin.html#details) |`/model/tethys/buoyancy_engine/current_volume`|[gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Publishes the current volume. Defaults to /buoyancy_engine if no `<namespace>` was defined. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] |`/model/tethys/chlorophyll`|[gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for chlorophyll based on data loaded through `csv`. |
|[[Science Sensors System\|Architectural-Overview#science-sensors-systems]] |`/model/tethys/current`|[gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for temperature based on data loaded through `csv`. |
|[[Science Sensors System\|Architectural-Overview#science-sensors-systems]] |`/model/tethys/salinity`| [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for salinity based on data loaded through `csv`. |
|[[Science Sensors System\|Architectural-Overview#science-sensors-systems]] |`/model/tethys/temperature`|[gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for temperature based on data loaded through `csv`. |
| [Deatachable Joint](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1DetachableJoint.html#details) |`/model/tethys/drop_weight`| [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html)| Listens on this topic for deattaching connections. Topic defined through `<topic>`. |
| [Joint Position Controller](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1JointPositionController.html#details) |`/model/tethys/joint/battery_joint/0/cmd_pos`| [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Joint position controller for the battery joint, defaults to "/model/<model_name>/joint/<joint_name>/<joint_index>/cmd_pos" if no `<topic>` is provided. |
| [Joint Position Controller](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1JointPositionController.html#details)  |`/model/tethys/joint/horizontal_fins_joint/0/cmd_pos`| [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Joint position controller for the horizontal fins joint, defaults to "/model/<model_name>/joint/<joint_name>/<joint_index>/cmd_pos" if no `<topic>` is provided. |
| [Joint Position Controller](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1JointPositionController.html#details)  |`/model/tethys/joint/vertical_fins_joint/0/cmd_pos`| [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Joint position controller for the vertical fins joint, defaults to "/model/<model_name>/joint/<joint_name>/<joint_index>/cmd_pos" if no `<topic>` is provided. |
| [Thruster](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1Thruster.html#details) |`/model/tethys/joint/propeller_joint/cmd_vel`| [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html) | Topic to receive joint velocity commands. The plugin will listen on the topic `/model/{namespace}/joint/{joint_name}/cmd_thrust`or `/model/{namespace}/joint/{joint_name}/cmd_vel` depending on the mode of operation (see `<velocity_control>`). |
| [Thruster](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1Thruster.html#details) |`/model/tethys/joint/propeller_joint/force` | [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html) | If `<use_angvel_cmd>` is set to true it publishes force in Newtons instead to `/model/{ns}/joint/{joint_name}/force`. |
| [IMU](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1Imu.html#details) |`/tethys/ahrs/imu`| [gz::msgs::IMU](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1IMUSensor.html) | Topic to publish IMU vertical position, angular velocity and lienar acceleration readings.|
| [Magnetometer](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1Magnetometer.html#details) |`/tethys/ahrs/magnetometer`| [gz::msgs::Magnetometer](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Magnetometer.html) | Topic to report the magnetic field in its current location. |
| [[Thethys Comm Plugin\|Architectural-Overview#tethys-comm-plugin]] |`/tethys/command_topic`| [lrauv_ignition_plugins::msgs:: LRAUVCommand](Message-definitions#lrauvcommand) | Topic on which robot commands are received. |
| [NavSat](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1NavSat.html#details) |`/tethys/navsat`| [gz::msgs::NavSat](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1NavSat.html) | Topic where NavSat reports position and velocity in spherical coordinates (latitude / longitude). Defined by `<topic>`. |
| [[Range Bearing Plugin\|Architectural-Overview#range-bearing]] | `/tethys/range_bearing/requests` | [rauv_ignition_plugins::msgs:: LRAUVRangeBearingRequest](Message-definitions#lrauvrangebearingrequest) | Topic where the plugin listens for range bearing requests. |
| [[Range Bearing Plugin\|Architectural-Overview#range-bearing]] | `/tethys/range_bearing/responses` | [lrauv_ignition_plugins::msgs:: LRAUVRangeBearingResponse](#lrauvrangebearingresponse) | Topic where the range bearing responses are published.|
| [[Thethys Comm Plugin\|Architectural-Overview#tethys-comm-plugin]] |`/tethys/state_topic`| [lrauv_ignition_plugins::msgs:: LRAUVState](Message-definitions#lrauvstate) | Topic on which robot state is published. |
| [Scene Broadcaster Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1SceneBroadcaster.html) |`/world/buoyant_tethys/dynamic_pose/info`| [gz::msgs::Pose_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Pose__V.html) |  Dynamic pose publisher, for non-static model poses. |
|[Scene Broadcaster Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1SceneBroadcaster.html) |`/world/buoyant_tethys/pose/info`| [gz::msgs::Pose_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Pose__V.html) | Pose publisher. |
|[Scene Broadcaster Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1SceneBroadcaster.html) |`/world/buoyant_tethys/scene/deletion`| [gz::msgs::UInt32_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1UInt32__V.html) | Topic used by the scene broadcaster to request entities to be removed.
|[Scene Broadcaster Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1SceneBroadcaster.html) |`/world/buoyant_tethys/state`| [gz::msgs::SerializedSetpMap](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1SerializedStepMap.html) | Topic where state is published |
| [[World Config Plugin\|Architectural-Overview#world-config-plugin]] |`/world/science_sensor/environment_data_path`| [gz::msgs::StringMsg](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1StringMsg.html) | This plugin will publish the data file path here when loaded through the GUI. |
|[Scene Broadcaster Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1SceneBroadcaster.html) |`/world/buoyant_tethys/scene/info`| [gz::msgs::Scene](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Scene.html) | Topic where scene are published. |
| [Gazebo Server](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1Server.html) |`/world/buoyant_tethys/clock`| [gz::msgs::Clock](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Clock.html) | Server world clock.|
|[Gazebo Server](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1Server.html) |`/world/buoyant_tethys/stats`| [gz::msgs::Clock](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Clock.html) | Provides statistics about the world, such as the time elapsed and the paused state.|
| [Gazebo Simulation Runner]() |`/clock`| [gz::msgs::Clock](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Clock.html) | Publishes Gazebo simulation time.|
| [Gazebo Simulation Runner]() |`/stats`| [gz::msgs::Clock](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Clock.html) | Provides statistics about the simulation, such as the time elapsed and the paused state. |

## Services

| Plugin/Entity responsible | Service | Message | Usage |
| ----------- | ----------- | ----------- | ----------- | 

/chloropyll
/temperature
/salinity


/gazebo/resource_paths/add
/gazebo/resource_paths/get
/gazebo/resource_paths/resolve
/gazebo/worlds
/gui/camera/view_control
/gui/follow
/gui/follow/offset
/gui/move_to
/gui/move_to/pose
/gui/view/collisions
/gui/view/com
/gui/view/frames
/gui/view/inertia
/gui/view/joints
/gui/view/transparent
/gui/view/wireframes
/marker
/marker/list
/marker_array
/model/tethys/battery/linear_battery/recharge/start
/model/tethys/battery/linear_battery/recharge/stop
/model/tethys/chlorophyll/set_rate
/model/tethys/current/set_rate
/model/tethys/salinity/set_rate
/model/tethys/temperature/set_rate

/science_data
/server_control

/tethys/ahrs/imu/set_rate
/tethys/ahrs/magnetometer/set_rate
/world/buoyant_tethys/control
/world/buoyant_tethys/control/state
/world/buoyant_tethys/create
/world/buoyant_tethys/create_multiple
/world/buoyant_tethys/disable_collision
/world/buoyant_tethys/enable_collision
/world/buoyant_tethys/generate_world_sdf
/world/buoyant_tethys/gui/info
/world/buoyant_tethys/level/set_performer
/world/buoyant_tethys/light_config
/world/buoyant_tethys/playback/control
/world/buoyant_tethys/remove
/world/buoyant_tethys/scene/graph
/world/buoyant_tethys/scene/info
/world/buoyant_tethys/set_physics
/world/buoyant_tethys/set_pose
/world/buoyant_tethys/set_pose_vector
/world/buoyant_tethys/set_spherical_coordinates
/world/buoyant_tethys/state
/world/buoyant_tethys/state_async
/world/buoyant_tethys/visual_config
/world/buoyant_tethys/wheel_slip
