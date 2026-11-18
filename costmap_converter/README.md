# File Structure

| File | Relevance | Dependencies | Used by |
| --- | --- | --- | --- |
| [CHANGELOG.rst](CHANGELOG.rst) | Records release changes and contributor history. | None | None |
| [CMakeLists.txt](CMakeLists.txt) | Configures this folder's build, installation or validation targets. | CMake | None |
| [README.md](README.md) | Indexes this folder and its maintained subfolders. | None | Developers |
| [costmap_converter_plugins.xml](costmap_converter_plugins.xml) | Registers the declared plugin classes and libraries. | None | [README.md](../README.md); [costmap_converter/CMakeLists.txt](CMakeLists.txt) |
| [include/](include/README.md) | Indexes this maintained subfolder. | None | Developers |
| [package.xml](package.xml) | Declares costmap_converter's ROS package identity and dependencies. | `ament_cmake`; `costmap_converter_msgs`; `geometry_msgs`; `libopencv-dev`; 8 other declared imports/includes | None |
| [src/](src/README.md) | Indexes this maintained subfolder. | None | Developers |
