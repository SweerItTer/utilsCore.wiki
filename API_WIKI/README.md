# utilsCore API 文档

> utilsCore - 嵌入式视觉系统硬件抽象和多媒体工具库

## 📖 文档概述

本文档库提供了 utilsCore 的完整 API 参考文档，涵盖所有头文件和实现文件的详细分析。

## 🏗️ 模块索引

### 硬件加速模块

| 模块 | 描述 | 文档 |
|------|------|------|
| **DMA** | DMA-BUF 缓冲区管理，支持零拷贝传输 | [DMA 模块](./dma/) |
| **DRM** | Direct Rendering Manager 显示管理 | [DRM 模块](./drm/) |
| **V4L2** | Video4Linux2 摄像头采集 | [V4L2 模块](./v4l2/) |
| **RGA** | Rockchip 2D 图形加速器 | [RGA 模块](./rga/) |
| **MPP** | Rockchip 媒体处理平台（编解码） | [MPP 模块](./mpp/) |

### 系统工具模块

| 模块 | 描述 | 文档 |
|------|------|------|
| **utils** | 通用工具类（线程池、队列、监控等） | [通用工具模块](./utils/) |
| **sys** | 系统监控（CPU、内存） | [系统监控模块](./sys/) |
| **mouse** | 鼠标事件监控 | [鼠标模块](./mouse/) |

### 参数控制模块

| 模块 | 描述 | 文档 |
|------|------|------|
| **v4l2param** | V4L2 参数控制和日志 | [V4L2 参数模块](./v4l2param/) |

---

## 📚 模块详细文档

### DMA 模块

- **[dmabuffer_wiki.md](./dma/dmabuffer_wiki.md)** - DMA-BUF 缓冲区管理
  - DmaBuffer 类：创建、导入、映射 DMA-BUF
  - 所有权管理和 RAII 封装
  - 使用示例

### DRM 模块

- **[devicecontroller_wiki.md](./drm/devicecontroller_wiki.md)** - DRM 设备控制器
  - DeviceController 类：设备初始化、资源管理
  - 热插拔处理机制
  - 平面资源查询

- **[drmlayer_wiki.md](./drm/drmlayer_wiki.md)** - DRM 图层管理
  - DrmLayer 类：Framebuffer 创建和更新
  - LayerProperties 结构体
  - Fence 同步机制

- **[planescompositor_wiki.md](./drm/planescompositor_wiki.md)** - DRM 平面合成器
  - PlanesCompositor 类：多图层合成
  - 原子提交和属性更新
  - Z-Order 管理

- **[drmbpp_wiki.md](./drm/drmbpp_wiki.md)** - DRM 格式定义
  - BPP 映射表
  - 平面信息计算
  - 格式转换工具

- **[README.md](./drm/README.md)** - DRM 模块总览

### V4L2 模块

- **[cameracontroller_wiki.md](./v4l2/cameracontroller_wiki.md)** - V4L2 相机控制器
  - CameraController 类：相机采集控制
  - Config 配置结构体
  - DMA-BUF 和 MMAP 支持
  - 回调机制

- **[frame_wiki.md](./v4l2/frame_wiki.md)** - 帧数据接口
  - Frame 类：统一帧数据接口
  - FrameMeta 结构体
  - 所有权管理

- **[formattool_wiki.md](./v4l2/formattool_wiki.md)** - V4L2 格式工具
  - 格式映射表
  - 平面缩放计算

- **[v4l2exception_wiki.md](./v4l2/v4l2exception_wiki.md)** - V4L2 异常定义

- **[README.md](./v4l2/README.md)** - V4L2 模块总览

### V4L2 参数模块

- **[paramcontrol_wiki.md](./v4l2param/paramcontrol_wiki.md)** - V4L2 参数控制
  - ParamControl 类：参数查询和设置
  - V4L2ControlInfo 结构体
  - diffParamInfo 方法

- **[paramlogger_wiki.md](./v4l2param/paramlogger_wiki.md)** - 参数日志

- **[paramprocessor_wiki.md](./v4l2param/paramprocessor_wiki.md)** - 异步参数处理
  - ParamProcessor 类：后台参数调整
  - Callback 回调机制
  - 重试机制

- **[README.md](./v4l2param/README.md)** - 参数模块总览

### RGA 模块

- **[rgaconverter_wiki.md](./rga/rgaconverter_wiki.md)** - RGA 转换器
  - RgaConverter 类：格式转换、缩放、填充
  - RgaParams 结构体
  - 单例模式

- **[rgaprocessor_wiki.md](./rga/rgaprocessor_wiki.md)** - RGA 处理流水线
  - RgaProcessor 类：异步 RGA 处理
  - Config 配置结构体
  - 缓冲池管理

- **[formattool_wiki.md](./rga/formattool_wiki.md)** - RGA 格式工具
  - RGA/DRM/V4L2 格式映射
  - 字节序转换说明

- **[README.md](./rga/README.md)** - RGA 模块总览

### MPP 模块

- **[encodercontext_wiki.md](./mpp/encodercontext_wiki.md)** - MPP 编码器上下文
- **[encodercore_wiki.md](./mpp/encodercore_wiki.md)** - MPP 编码核心
- **[jpegencoder_wiki.md](./mpp/jpegencoder_wiki.md)** - JPEG 编码器
- **[streamwriter_wiki.md](./mpp/streamwriter_wiki.md)** - 流写入器
- **[mppresourceguard_wiki.md](./mpp/mppresourceguard_wiki.md)** - MPP 资源管理
- **[filetools_wiki.md](./mpp/filetools_wiki.md)** - 文件工具
- **[formattool_wiki.md](./mpp/formattool_wiki.md)** - MPP 格式工具
- **[README.md](./mpp/README.md)** - MPP 模块总览

### 系统监控模块

- **[cpuMonitor_wiki.md](./sys/cpumonitor_wiki.md)** - CPU 监控
- **[memoryMonitor_wiki.md](./sys/memorymonitor_wiki.md)** - 内存监控
- **[base_wiki.md](./sys/base_wiki.md)** - 基础工具
- **[README.md](./sys/README.md)** - 系统监控模块总览

### 鼠标模块

- **[watcher_wiki.md](./mouse/watcher_wiki.md)** - 鼠标事件监控
- **[README.md](./mouse/README.md)** - 鼠标模块总览

### 通用工具模块

- **[asyncthreadpool_wiki.md](./utils/asyncthreadpool_wiki.md)** - 异步线程池
- **[fdwrapper_wiki.md](./utils/fdwrapper_wiki.md)** - 文件描述符包装
- **[fencewatcher_wiki.md](./utils/fencewatcher_wiki.md)** - Fence 监控
- **[fixedsizepool_wiki.md](./utils/fixedsizepool_wiki.md)** - 固定大小对象池
- **[logger_wiki.md](./utils/logger_wiki.md)** - 日志系统
- **[objectspool_wiki.md](./utils/objectspool_wiki.md)** - 对象池
- **[orderedqueue_wiki.md](./utils/orderedqueue_wiki.md)** - 有序队列
- **[progressbar_wiki.md](./utils/progressbar_wiki.md)** - 进度条
- **[safequeue_wiki.md](./utils/safequeue_wiki.md)** - 安全队列
- **[sharedbufferstate_wiki.md](./utils/sharedbufferstate_wiki.md)** - 共享缓冲区状态
- **[simplevariant_wiki.md](./utils/simplevariant_wiki.md)** - 变体类型
- **[threadpauser_wiki.md](./utils/threadpauser_wiki.md)** - 线程暂停器
- **[threadutils_wiki.md](./utils/threadutils_wiki.md)** - 线程工具
- **[types_wiki.md](./utils/types_wiki.md)** - 类型定义
- **[udevmonitor_wiki.md](./utils/udevmonitor_wiki.md)** - udev 监控
- **[concurrentqueue_wiki.md](./utils/concurrentqueue_wiki.md)** - 并发队列
- **[README.md](./utils/README.md)** - 通用工具模块总览

---

## 🔗 快速导航

### 按功能查找

| 功能 | 模块 | 类 |
|------|------|-----|
| DMA-BUF 管理 | DMA | DmaBuffer |
| 显示输出 | DRM | DeviceController, DrmLayer, PlanesCompositor |
| 摄像头采集 | V4L2 | CameraController, Frame |
| 格式转换 | RGA | RgaConverter, RgaProcessor |
| 参数控制 | v4l2param | ParamControl, ParamProcessor |
| 视频编码 | MPP | EncoderCore, JpegEncoder |
| 线程管理 | utils | asyncThreadPool, ThreadPauser |
| 队列管理 | utils | ConcurrentQueue, SafeQueue, OrderedQueue |
| 系统监控 | sys | CpuMonitor, MemoryMonitor |
| 热插拔 | utils | UdevMonitor |

### 按文件查找

| 头文件 | 功能 | 关键类 |
|--------|------|--------|
| `dma/dmaBuffer.h` | DMA-BUF 管理 | DmaBuffer |
| `drm/deviceController.h` | DRM 设备控制 | DeviceController |
| `drm/drmLayer.h` | DRM 图层 | DrmLayer |
| `drm/planesCompositor.h` | DRM 合成 | PlanesCompositor |
| `v4l2/cameraController.h` | 摄像头采集 | CameraController |
| `v4l2/frame.h` | 帧数据 | Frame |
| `rga/rgaProcessor.h` | RGA 处理 | RgaProcessor |
| `mpp/jpegEncoder.h` | JPEG 编码 | JpegEncoder |
| `utils/asyncThreadPool.h` | 线程池 | asyncThreadPool |
| `utils/threadPauser.h` | 线程控制 | ThreadPauser |

---

## 📖 文档格式说明

每个模块文档包含以下部分：

1. **模块概述** - 职责、用途、适用场景
2. **依赖关系** - 需要的其他模块
3. **类/结构体分析** - 每个类的详细说明
4. **方法 API 文档** - 包括：
   - 方法签名
   - 参数说明（输入）
   - 返回值说明（输出）
   - 所有权归属
   - 使用注意事项
   - 使用例程（伪代码）
5. **数据结构文档** - 关键结构体说明
6. **所有权规则总结** - 表格形式
7. **线程安全说明** - 同步机制
8. **典型使用场景** - 完整示例

---

## 🛠️ 使用指南

### 依赖要求

- **目标平台**: RK356x (ARMv8.2-A)
- **编译环境**: Ubuntu 20.04+ (x86_64)
- **工具链**: GCC 9.0+ (C++14)
- **依赖库**:
  - Rockchip MPP SDK
  - Rockchip RGA SDK
  - libdrm
  - libudev
  - pthread

### 编译说明

```bash
# 作为子模块使用
git submodule add https://github.com/SweerItTer/utilsCore.git third_party/utils
git submodule update --init --recursive

# CMakeLists.txt
add_subdirectory(third_party/utils)
target_link_libraries(your_app utils pthread)
```

### 最小示例

```cpp
#include <v4l2/cameraController.h>

int main() {
    CameraController::Config cfg;
    cfg.device = "/dev/video0";
    cfg.width = 1280;
    cfg.height = 720;
    cfg.format = V4L2_PIX_FMT_NV12;
    cfg.use_dmabuf = true;

    CameraController camera(cfg);
    camera.setFrameCallback([](FramePtr frame) {
        printf("Frame: %dx%d\n", frame->meta.w, frame->meta.h);
    });

    camera.start();
    sleep(10);
    camera.stop();
    return 0;
}
```

---

**文档版本**: 1.0  

**作者**: [SweerItTer](https://github.com/SweerItTer)

**最后更新**: 2026-01-30