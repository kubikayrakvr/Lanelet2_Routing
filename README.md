# Lanelet2_Routing

Map visualization and route planning in RViz, built on [Lanelet2](https://github.com/fzi-forschungszentrum-informatik/Lanelet2) and OpenStreetMap (`.osm`) lane maps. It's an early prototype of the routing layer I later built on for a behavior planner for autonomous vehicles.

> **ROS 1 (catkin)**, C++. This is an older prototype: it works as a foundation, but it needs some setup before it runs on a new machine (see [Setup](#setup)).

## What it does
Load a lanelet map, show it in RViz, then click points in RViz to plan routes on it:

- find and publish the shortest path between a start and a goal point
- if only a start point is given, find the path to the closest docking area
- dock into any docking area it meets on the path
- create an overtake point from a published point

## Packages
| Package | Role |
|---|---|
| [`map_creation`](src/map_creation) | Loads and saves the lanelet2 map and publishes it to RViz as a marker array (`map_visual`) |
| [`path_setter`](src/path_setter) | Turns clicked RViz points into start/goal/overtake lanelets and publishes the shortest path |

### Topics
| Topic | Type | Direction |
|---|---|---|
| `map_visual` | `visualization_msgs/MarkerArray` | published by `map_creation` |
| `initialpose` | `geometry_msgs/PoseWithCovarianceStamped` | start point, set in RViz |
| `move_base_simple/goal` | `geometry_msgs/PoseStamped` | goal point, set in RViz |
| `clicked_point` | `geometry_msgs/PointStamped` | overtake point, set in RViz |
| `start_id`, `goal_id`, `overtake_id` | `std_msgs/Int64` | id of the lanelet under each clicked point |
| `dock_id` | `std_msgs/Int64` | id of the docking area closest to the start point |
| `shortest_path` | `nav_msgs/Path` | the planned route |

## Requirements
- ROS 1 with `roscpp`, `rviz`, `nav_msgs`, `geometry_msgs`, `std_msgs`, `visualization_msgs`
- The Lanelet2 libraries: `lanelet2_core`, `lanelet2_io`, `lanelet2_routing`
- Eigen

## Setup
1. Put this repo's `src/` packages in your catkin workspace and build:
   ```bash
   cd ~/catkin_ws && catkin_make
   source devel/setup.bash
   ```
2. **Set your map path.** The map file path is hardcoded in the C++ sources and points to the author's machine (`/home/qb/catkin_ws/src/map_creation/maps/...`). Change it to your own `.osm` map in these files:
   - `src/map_creation/src/map_loader.cpp`
   - `src/map_creation/src/map_visual.cpp`
   - `src/path_setter/src/start_lane.cpp`
   - `src/path_setter/src/goal_lane.cpp`
   - `src/path_setter/src/overtake_lane.cpp`
   - `src/path_setter/src/route_finder.cpp`

   The map itself isn't included in the repo.
3. Rebuild, then run:
   ```bash
   roslaunch path_setter path_visual.launch
   ```
   This starts the map node, the path node and RViz. Add the `map_visual` marker array and the `shortest_path` path in RViz, then set a start (2D Pose Estimate), a goal (2D Nav Goal) and an overtake point (Publish Point).

## Known limitations
- Map paths are hardcoded (see above). Turning them into a ROS parameter would be the first improvement.
- The `rviz_reader_templates` folder holds the small subscriber nodes used to read the clicked points. They're templates, not wired into the launch file.

## License
MIT. See [LICENSE](LICENSE).
