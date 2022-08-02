Science data is loaded by the [Science Sensors Plugin](https://github.com/osrf/lrauv/wiki/Architectural-Overview#science-sensors-system) to generate salinity, temperature, chlorophyll and current sensors. Values are read from a [csv](https://en.wikipedia.org/wiki/Comma-separated_values) file with the following fields, indicating their names in the first line of the file:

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

In order to load new data files the [[World Config Plugin|Architectural-Overview#world-config-plugin]] interface, the [[/world/science_sensor/environment_data_path topic|API#science-sensors-system]] or the [[<data_path> option|Configuration#science-sensors-system]] can be used.

Examples of science data can be found in the [data directory](https://github.com/osrf/lrauv/tree/main/lrauv_ignition_plugins/data) of this repository.