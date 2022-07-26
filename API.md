



## Topics

| Plugin/Entity responsible | Topic | Message | Usage |
| ----------- | ----------- | ----------- | ----------- | 
| [[Acoustic Comms Plugin\|Architectural-Overview#acoustic-comms-pugin]] | `/comms/internal` | | Default topic on which to send and listen for internal packets. A prefix can be set through conifiguration.|
| [[Acoustic Comms Plugin\|Architectural-Overview#acoustic-comms-pugin]]  | `/comms/external/<address>/rx` | lrauv_ignition_plugins.msgs.LRAUVAcousticMessage |Topic on which this plugin will publish received messages. |
| [[Acoustic Comms Plugin\|Architectural-Overview#acoustic-comms-pugin]]  | `/comms/external/<address>/tx` | lrauv_ignition_plugins.msgs.LRAUVAcousticMessage |This is where the plugin receives the data. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] | `/chlorophyll` | [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for chlorophyll based on data loaded through `csv`. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] | `/temperature` | [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for temperature based on data loaded through `csv`. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] | `/salinity` | [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for salinity based on data loaded through `csv`. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] | `/current` | [gz::msgs::Vector3d](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Vector3d.html) | Sensor readings for current based on data loaded through `csv`. |
| [Linear Battery Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1LinearBatteryPlugin.html#details) |`/model/tethys/battery/linear_battery/state`| [gz::msgs.BatteryState](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1BatteryState.html) | State of the linear battery. This plugin may publish other topics if enabled through the SDF configuration. |
|[Buoyancy Engine](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1BuoyancyEnginePlugin.html#details) |`/model/tethys/buoyancy_engine`|[ignition::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Subscribes to this topic. This is the set point for the engine. Defaults to /buoyancy_engine if no `<namespace>` was defined. |
| [Buoyancy Engine](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1BuoyancyEnginePlugin.html#details) |`/model/tethys/buoyancy_engine/current_volume`|[ignition::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Publishes the current volume. Defaults to /buoyancy_engine if no `<namespace>` was defined. |
| [[Science Sensors System\|Architectural-Overview#science-sensors-systems]] |`/model/tethys/chlorophyll`|[gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for chlorophyll based on data loaded through `csv`. |
|[[Science Sensors System\|Architectural-Overview#science-sensors-systems]] |`/model/tethys/current`|[gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for temperature based on data loaded through `csv`. |
|[[Science Sensors System\|Architectural-Overview#science-sensors-systems]] |`/model/tethys/salinity`| [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for salinity based on data loaded through `csv`. |
|[[Science Sensors System\|Architectural-Overview#science-sensors-systems]] |`/model/tethys/temperature`|[gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for temperature based on data loaded through `csv`. |
| [Deatachable Joint](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1DetachableJoint.html#details) |`/model/tethys/drop_weight`| [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html)| Listens on this topic for deattaching connections. Topic defined through `<topic>`. |

||`/model/tethys/joint/battery_joint/0/cmd_pos`||
||`/model/tethys/joint/horizontal_fins_joint/0/cmd_pos`||
||`/model/tethys/joint/propeller_joint/cmd_vel`||
||`/model/tethys/joint/propeller_joint/force`||
||`/model/tethys/joint/vertical_fins_joint/0/cmd_pos`||

||`/science_data`||

||`/tethys/ahrs/imu`||

||`/tethys/ahrs/magnetometer`||

||`/tethys/command_topic`||
||`/tethys/navsat`||
||`/tethys/range_bearing/responses`||
||`/tethys/state_topic`||
| |`/world/buoyant_tethys/clock`||
| |`/world/buoyant_tethys/dynamic_pose/info`||
||`/world/buoyant_tethys/pose/info`||
||`/world/buoyant_tethys/scene/deletion`||
||`/world/buoyant_tethys/scene/info`||
||`/world/buoyant_tethys/state`||
||`/world/buoyant_tethys/stats`||
||`/world/science_sensor/environment_data_path`||
| Gazebo |`/clock`| gz.msgs.Clock | Publishes Gazebo simulation time.|
| Gazebo |`/stats`| gz.msgs.WorldStatistics | Provides statistics about the world, such as the time elapsed and the paused state. |

## Services

/chloropyll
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
/salinity
/science_data
/server_control
/temperature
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