# File Structure

| File | Relevance | Dependencies | Used by |
| --- | --- | --- | --- |
| [README.md](README.md) | Indexes this folder and its maintained subfolders. | None | Developers |
| [background_subtractor.cpp](background_subtractor.cpp) | Implements background subtractor operations. | [background_subtractor.h](../../include/costmap_converter/costmap_to_dynamic_obstacles/background_subtractor.h); `opencv2` headers | [costmap_converter/CMakeLists.txt](../../CMakeLists.txt) |
| [blob_detector.cpp](blob_detector.cpp) | Implements blob detector operations. | [blob_detector.h](../../include/costmap_converter/costmap_to_dynamic_obstacles/blob_detector.h); C++ standard/system library; `opencv2` headers | [costmap_converter/CMakeLists.txt](../../CMakeLists.txt) |
| [costmap_to_dynamic_obstacles.cpp](costmap_to_dynamic_obstacles.cpp) | Implements costmap to dynamic obstacles operations. | [costmap_to_dynamic_obstacles.h](../../include/costmap_converter/costmap_to_dynamic_obstacles/costmap_to_dynamic_obstacles.h); `pluginlib` headers; `tf2_geometry_msgs` headers; `tf2` headers | [costmap_converter/CMakeLists.txt](../../CMakeLists.txt) |
