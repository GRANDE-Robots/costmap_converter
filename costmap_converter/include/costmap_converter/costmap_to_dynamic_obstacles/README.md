# File Structure

| File | Relevance | Dependencies | Used by |
| --- | --- | --- | --- |
| [README.md](README.md) | Indexes this folder and its maintained subfolders. | None | Developers |
| [background_subtractor.h](background_subtractor.h) | Perform background subtraction to extract the "moving" foreground. | `opencv2` headers | [costmap_to_dynamic_obstacles.h](costmap_to_dynamic_obstacles.h); [background_subtractor.cpp](../../../src/costmap_to_dynamic_obstacles/background_subtractor.cpp) |
| [blob_detector.h](blob_detector.h) | Detect blobs in image (specialized for dynamic obstacles in the costmap). | `opencv2` headers | [costmap_to_dynamic_obstacles.h](costmap_to_dynamic_obstacles.h); [blob_detector.cpp](../../../src/costmap_to_dynamic_obstacles/blob_detector.cpp) |
| [costmap_to_dynamic_obstacles.h](costmap_to_dynamic_obstacles.h) | This class converts the costmap_2d into dynamic obstacles. | [costmap_converter_interface.h](../costmap_converter_interface.h); [background_subtractor.h](background_subtractor.h); [blob_detector.h](blob_detector.h); [Ctracker.h](multitarget_tracker/Ctracker.h); C++ standard/system library; `nav_msgs` headers; `opencv2` headers; `pluginlib` headers; 1 other declared imports/includes | [costmap_to_dynamic_obstacles.cpp](../../../src/costmap_to_dynamic_obstacles/costmap_to_dynamic_obstacles.cpp) |
