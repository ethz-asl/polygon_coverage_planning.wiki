The easiest way to plan a coverage path in a satellite map is to use @gareth-cross [rviz_satellite](https://github.com/gareth-cross/rviz_satellite).

# Getting started
Install [polygon_coverage_planning](https://github.com/ethz-asl/polygon_coverage_planning) and [rviz_satellite](https://github.com/gareth-cross/rviz_satellite) into your catkin workspace. Then 
```
roslaunch polygon_coverage_ros coverage_planner_satellite.launch
```
which will load a special ENU home point and RVIZ configuration to display the satellite map. Here you can use the user interface to [generate a polygon and plan a coverage pattern](https://github.com/ethz-asl/polygon_coverage_planning#coverage-planning).

![Generating a polygon in a satellite map.](https://user-images.githubusercontent.com/11293852/76071560-c3a00a00-5f96-11ea-9c77-08bf82b2187a.png)

![Planning a coverage path in a polygon map.](https://user-images.githubusercontent.com/11293852/76071572-c7339100-5f96-11ea-8c3c-4686eb0c6dd1.png)

# Transform into WGS84
The coverage path waypoints which are received through the service call or waypoint list message `/waypoint_list` can be transformed by the receiving node for example using @michaelpantic [geotf](https://github.com/ethz-asl/geodetic_utils/tree/master/geotf). This tool lets you define a geotf object with [an ENU frame](https://github.com/ethz-asl/geodetic_utils/blob/master/geotf/include/geotf/geodetic_converter.h#L51-L57) (the same that your map is using), and a [WGS84 frame](https://github.com/ethz-asl/ethz_piksi_ros/blob/master/piksi_multi_cpp/src/sbp_callback_handler/geotf_handler.cc#L22), and [transform positions from ENU to WGS84](https://github.com/ethz-asl/geodetic_utils/blob/master/geotf/include/geotf/geodetic_converter.h#L81-L86).

