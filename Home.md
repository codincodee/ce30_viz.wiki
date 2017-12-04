## CE30数据可视化开发库

#### 概述

- ce30\_viz是可视化CE30输出数据的开发库。目前包含了点云可视化库 ce30\_pcviz、点云显示终端ce30\_pointcloud\_viewer以及深度图显示终端ce30\_depthimage\_viewer。上述组件均可在Windows与Linux两个平台下编译运行。
- ce30\_pointcloud\_viewer与ce30\_depthimage\_viewer需要依赖北醒CE30驱动库ce30\_driver。关于ce30\_driver请参考[这里](https://github.com/codincodee/ce30_driver/wiki)。

![ce30_pointcloud_viewer](ce30_pointcloud_viewer_overview.png)

![ce30_depthimage_viewer](ce30_depthimage_viewer_overview.png)

#### 版本号

- v1.0.0
- [历史版本](历史版本) 
- [未来版本](未来版本) 

#### 推荐配置

**ce30_pcviz**

- Ubuntu 16.04 x86_64 或 Windows 7 64位
- PCL 1.2
- Boost 1.65.0
- CMake 2.8.1
- GCC-C++ 5.4.0 或 MSVC 2015 64位
- C++11
- ce30_driver 1.0.2

**ce30_depthimage_viewer**

- ce30_pcviz
- Qt 5.9

**ce30_pointcloud_viewer**

- ce30_pcviz
- Qt 5.9