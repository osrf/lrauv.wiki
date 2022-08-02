The communication with the LRAUV is done using [Gazebo transport](https://gazebosim.org/libs/transport). It provides message passing, services, and data logging. It can use either topics or services. To have a look at what are the main ones that will be used in an LRAUV simulation here is a snapshot of the common ones when running something like `gz sim buoyant_tethys.sdf`.

## Topics

Here are the topics clasified by the Plugin or Entity responsible of them.

### [[Acoustic Comms Plugin\|Architectural-Overview#acoustic-comms-pugin]]

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
| `/comms/internal` | [lrauv_ignition_plugins::msgs:: LRAUVInternalComms](Message-definitions#lrauvinternalcomms) | Default topic on which to send and listen for internal packets. A prefix can be set through conifiguration.|
| `/comms/external/<address>/rx` | [lrauv_ignition_plugins::msgs:: LRAUVAcousticMessage](Message-definitions#lrauvacousticmessage) |Topic on which this plugin will publish received messages. |
| `/comms/external/<address>/tx` | [lrauv_ignition_plugins::msgs:: LRAUVAcousticMessage](Message-definitions#lrauvacousticmessage) |This is where the plugin receives the data. |

### [[Science Sensors System\|Architectural-Overview#science-sensors-system]]

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
| `/chlorophyll` | [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for chlorophyll based on data loaded through `csv`. |
| `/temperature` | [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for temperature based on data loaded through `csv`. |
| `/salinity` | [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for salinity based on data loaded through `csv`. |
| `/current` | [gz::msgs::Vector3d](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Vector3d.html) | Sensor readings for current based on data loaded through `csv`. |
|`/science_data`| [gz::msgs::PointCloudPacked](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1PointCloudPacked.html) | Topic to publish the science data point cloud.|
|`/model/tethys/chlorophyll`|[gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for chlorophyll based on data loaded through `csv`. |
|`/model/tethys/current`|[gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for temperature based on data loaded through `csv`. |
|`/model/tethys/salinity`| [gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for salinity based on data loaded through `csv`. |
|`/model/tethys/temperature`|[gz::msgs::Float_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Float__V.html) | Sensor readings for temperature based on data loaded through `csv`. |
| `/world/science_sensor/environment_data_path` | [gz::msgs::StringMsg](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1StringMsg.html) | Subscribes to this topic for updates on new environment data files.|


### [Linear Battery Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1LinearBatteryPlugin.html#details)

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/model/tethys/battery/linear_battery/state`| [gz::msgs.BatteryState](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1BatteryState.html) | State of the linear battery. This plugin may publish other topics if enabled through the SDF configuration. |

### [Buoyancy Engine](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1BuoyancyEnginePlugin.html#details)

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/model/tethys/buoyancy_engine`|[gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Subscribes to this topic. This is the set point for the engine. Defaults to /buoyancy_engine if no `<namespace>` was defined. |
|`/model/tethys/buoyancy_engine/current_volume`|[gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Publishes the current volume. Defaults to /buoyancy_engine if no `<namespace>` was defined. |

### [Deatachable Joint](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1DetachableJoint.html#details) 

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/model/tethys/drop_weight`| [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html)| Listens on this topic for deattaching connections. Topic defined through `<topic>`. |

### [Joint Position Controller](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1JointPositionController.html#details) 

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/model/tethys/joint/battery_joint/0/cmd_pos`| [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Joint position controller for the battery joint, defaults to "/model/<model_name>/joint/<joint_name>/<joint_index>/cmd_pos" if no `<topic>` is provided. |
|`/model/tethys/joint/horizontal_fins_joint/0/cmd_pos`| [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Joint position controller for the horizontal fins joint, defaults to "/model/<model_name>/joint/<joint_name>/<joint_index>/cmd_pos" if no `<topic>` is provided. |
|`/model/tethys/joint/vertical_fins_joint/0/cmd_pos`| [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Joint position controller for the vertical fins joint, defaults to "/model/<model_name>/joint/<joint_name>/<joint_index>/cmd_pos" if no `<topic>` is provided. |

### [Thruster](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1Thruster.html#details)

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/model/tethys/joint/propeller_joint/cmd_vel`| [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html) | Topic to receive joint velocity commands. The plugin will listen on the topic `/model/{namespace}/joint/{joint_name}/cmd_thrust`or `/model/{namespace}/joint/{joint_name}/cmd_vel` depending on the mode of operation (see `<velocity_control>`). |
|`/model/tethys/joint/propeller_joint/force` | [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html) | If `<use_angvel_cmd>` is set to true it publishes force in Newtons instead to `/model/{ns}/joint/{joint_name}/force`. |

### [IMU](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1Imu.html#details)

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/tethys/ahrs/imu`| [gz::msgs::IMU](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1IMUSensor.html) | Topic to publish IMU vertical position, angular velocity and lienar acceleration readings.|

### [Magnetometer](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1Magnetometer.html#details)

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/tethys/ahrs/magnetometer`| [gz::msgs::Magnetometer](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Magnetometer.html) | Topic to report the magnetic field in its current location. |

### [[Thethys Comm Plugin\|Architectural-Overview#tethys-comm-plugin]]

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/tethys/command_topic`| [lrauv_ignition_plugins::msgs:: LRAUVCommand](Message-definitions#lrauvcommand) | Topic on which robot commands are received. |
|`/tethys/state_topic`| [lrauv_ignition_plugins::msgs:: LRAUVState](Message-definitions#lrauvstate) | Topic on which robot state is published. |
|`/tethys/navsat`| [gz::msgs::NavSat](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1NavSat.html) | Topic where NavSat reports position and velocity in spherical coordinates (latitude / longitude). Defined by `<topic>`. |

### [[World Comm Plugin|Architectural-Overview#world-comm-plugin]]

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
| `/lrauv/init` | [lrauv_ignition_plugins::msgs::LRAUVInit](Message-definitions#lrauvinit) | Listens here to spawn new vehicles. |

### [[Range Bearing Plugin|Architectural-Overview#range-bearing]]

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
| `/tethys/range_bearing/requests` | [lrauv_ignition_plugins::msgs:: LRAUVRangeBearingRequest](Message-definitions#lrauvrangebearingrequest) | Topic where the plugin listens for range bearing requests. |
| `/tethys/range_bearing/responses` | [lrauv_ignition_plugins::msgs:: LRAUVRangeBearingResponse](Message-definitions#lrauvrangebearingresponse) | Topic where the range bearing responses are published.|

### [Scene Broadcaster Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1SceneBroadcaster.html)

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/world/buoyant_tethys/dynamic_pose/info`| [gz::msgs::Pose_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Pose__V.html) |  Dynamic pose publisher, for non-static model poses. |
|`/world/buoyant_tethys/pose/info`| [gz::msgs::Pose_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Pose__V.html) | Pose publisher. |
|`/world/buoyant_tethys/scene/deletion`| [gz::msgs::UInt32_V](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1UInt32__V.html) | Topic used by the scene broadcaster to request entities to be removed.
|`/world/buoyant_tethys/state`| [gz::msgs::SerializedSetpMap](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1SerializedStepMap.html) | Topic where state is published |
|`/world/buoyant_tethys/scene/info`| [gz::msgs::Scene](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Scene.html) | Topic where scene are published. |

### [[World Config Plugin\|Architectural-Overview#world-config-plugin]]

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/world/science_sensor/environment_data_path`| [gz::msgs::StringMsg](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1StringMsg.html) | This plugin will publish the data file path here when loaded through the GUI. |

### [Gazebo Server](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1Server.html)

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/world/buoyant_tethys/clock`| [gz::msgs::Clock](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Clock.html) | Server world clock.|
|`/world/buoyant_tethys/stats`| [gz::msgs::Clock](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Clock.html) | Provides statistics about the world, such as the time elapsed and the paused state.|

### Gazebo Simulation Runner

| Topic | Message | Usage |
| ----------- | ----------- | ----------- | 
|`/clock`| [gz::msgs::Clock](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Clock.html) | Publishes Gazebo simulation time.|
|`/stats`| [gz::msgs::Clock](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Clock.html) | Provides statistics about the simulation, such as the time elapsed and the paused state. |

## Services

Most of the services that appear when running `gz sim buoyant_tethys.sdf` belong to gazebo plugins so please refer to the [official Gazebo documentation] for more info. The services more closely related to LRAUV, clasified by their plugin or entity responsible are:

### [[Science Sensors System\|Architectural-Overview#science-sensors-system]]

| Message to receive | Message sent | Usage |
| ----------- | ----------- | ----------- | 
| `/model/tethys/chlorophyll/set_rate` | [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html) | [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html) | Sets the rate for the chlorophyll sensor. |
| `/model/tethys/current/set_rate` | [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html) | [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html) | Sets the rate for the current sensor. |
| `/model/tethys/salinity/set_rate` | [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html) | [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html) | Sets the rate for the salinity sensor. |
| `/model/tethys/temperature/set_rate` | [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html) | [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html) | Sets the rate for the temperature sensor. |
| `/science_data` | [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html)| [gz::msgs::PointCloudPacked](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1PointCloudPacked.html) | Service to request the science data point cloud.|

### [Linear Battery Plugin](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1LinearBatteryPlugin.html#details)

| Message to receive | Message sent | Usage |
| ----------- | ----------- | ----------- | 
| `/model/tethys/battery/linear_battery/recharge/start` | [gz::msgs::Boolean](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Boolean.html) | [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html)| Start recharging battery. |
| `/model/tethys/battery/linear_battery/recharge/stop` | [gz::msgs::Boolean](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Boolean.html) | [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html)| Stop recharging battery. |

### [IMU](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1Imu.html#details) 

| Message to receive | Message sent | Usage |
| ----------- | ----------- | ----------- | 
|`/tethys/ahrs/imu/set_rate`| [gz::msgs::IMU](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1IMUSensor.html) | [gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| Set IMU sensor rate. |

### [Magnetometer](https://gazebosim.org/api/gazebo/6.9/classignition_1_1gazebo_1_1systems_1_1Magnetometer.html#details)

| Message to receive | Message sent | Usage |
| ----------- | ----------- | ----------- | 
|`/tethys/ahrs/magnetometer/set_rate`|[gz::msgs::Double](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Double.html)| [gz::msgs::Empty](https://gazebosim.org/api/msgs/8.4/classignition_1_1msgs_1_1Empty.html) | Set magnetometer sensor rate. 
