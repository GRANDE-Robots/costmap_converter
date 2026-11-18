# File Structure

| File | Relevance | Dependencies | Used by |
| --- | --- | --- | --- |
| [README.md](README.md) | Indexes this folder and its maintained subfolders. | None | Developers |
| [costmap_to_dynamic_obstacles/](costmap_to_dynamic_obstacles/README.md) | Indexes this maintained subfolder. | None | Developers |
| [costmap_to_lines_convex_hull.cpp](costmap_to_lines_convex_hull.cpp) | Implements costmap to lines convex hull operations. | [costmap_to_lines_convex_hull.h](../include/costmap_converter/costmap_to_lines_convex_hull.h); [misc.h](../include/costmap_converter/misc.h); `pluginlib` headers | [costmap_converter/CMakeLists.txt](../CMakeLists.txt) |
| [costmap_to_lines_ransac.cpp](costmap_to_lines_ransac.cpp) | Implements costmap to lines ransac operations. | [costmap_to_lines_ransac.h](../include/costmap_converter/costmap_to_lines_ransac.h); `pluginlib` headers | [costmap_converter/CMakeLists.txt](../CMakeLists.txt) |
| [costmap_to_polygons.cpp](costmap_to_polygons.cpp) | Douglas-Peucker Algorithm for fitting lines into ordered set of points. | [costmap_to_polygons.h](../include/costmap_converter/costmap_to_polygons.h); [misc.h](../include/costmap_converter/misc.h); `pluginlib` headers | [costmap_converter/CMakeLists.txt](../CMakeLists.txt) |
| [costmap_to_polygons_concave.cpp](costmap_to_polygons_concave.cpp) | Implements costmap to polygons concave operations. | [costmap_to_polygons_concave.h](../include/costmap_converter/costmap_to_polygons_concave.h); `pluginlib` headers | [costmap_converter/CMakeLists.txt](../CMakeLists.txt) |
