# Costmap converter

```mermaid
flowchart LR
    M["Nav2 local costmap"] --> P["Converter on a private ROS node<br/>inside the TEB controller process"]
    P -->|"polygonal obstacles"| T["Timed Elastic Band optimizer"]
```

From the sourced ROS 2 workspace, run `colcon build --packages-up-to costmap_converter`.

## TEB configuration

TEB forwards the nested `costmap_converter` block to the selected plugin.

```yaml
controller_server:
  ros__parameters:
    FollowPath:
      costmap_converter_plugin: "costmap_converter::CostmapToPolygonsDBSMCCH"
      costmap_converter_spin_thread: true
      costmap_converter:
        cluster_max_distance: 0.4
        cluster_min_pts: 2
        cluster_max_pts: 30
        convex_hull_min_pt_separation: 0.1
```

The private node has no external executor, so disabling its spin thread makes configuration fail. The dynamic-obstacle plugin receives the actual Nav2 costmap global
frame and uses the controller's ROS clock for its output timestamps.

Available plugins are listed in
[`costmap_converter/costmap_converter_plugins.xml`](costmap_converter/costmap_converter_plugins.xml).
The package retains the upstream BSD license and contributor attribution. The
multitarget tracker retains its separate GPLv3 license notices.

For changes to this fork’s guides, follow the [GRANDE documentation guide](https://github.com/GRANDE-Robots/grande/blob/ros2/grande/docs/documentation.md).
