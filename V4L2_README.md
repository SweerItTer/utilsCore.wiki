# V4L2 模块 API 文档

## 概述

V4L2 模块提供 Linux Video4Linux2 设备的封装，支持相机采集、参数控制等功能。

## 模块组成

### 核心类

| 类 | 文档 | 说明 |
|----|------|------|
| `CameraController` | [cameracontroller_wiki.md](./cameracontroller_wiki.md) | V4L2 摄像头控制器 |
| `Frame` | [frame_wiki.md](./frame_wiki.md) | 帧数据接口 |
| `V4L2Exception` | [v4l2exception_wiki.md](./v4l2exception_wiki.md) | V4L2 异常类 |

### 工具类

| 类 | 文档 | 说明 |
|----|------|------|
| `FormatTool` | [formattool_wiki.md](./formattool_wiki.md) | V4L2 格式工具 |

## 功能特性

### 相机采集

- 支持 MMAP 和 DMA-BUF 两种内存模式
- 异步帧采集和回调机制
- 缓冲区管理
- 线程控制

### 参数控制

- 亮度、对比度、饱和度等参数调整
- 自动曝光和白平衡
- 参数查询和设置

### 格式支持

- NV12, YUV420P 等 YUV 格式
- RGB565, RGB24, RGBA32 等 RGB 格式
- 多平面格式支持

## 数据流

### 采集流程

```
V4L2 设备 → CameraController → FramePtr → 回调 → 上层处理
```

### 内存模式

#### MMAP 模式

```
V4L2 分配缓冲区 → mmap 映射 → 用户空间访问
```

#### DMA-BUF 模式

```
V4L2 分配 DMA-BUF → fd 共享 → 零拷贝传输
```

## 使用示例

### 基本采集

```cpp
// 配置参数
CameraController::Config cfg;
cfg.device = "/dev/video0";
cfg.width = 1920;
cfg.height = 1080;
cfg.format = V4L2_PIX_FMT_NV12;
cfg.use_dmabuf = true;

// 创建控制器
CameraController camera(cfg);

// 设置回调
camera.setFrameCallback([](FramePtr frame) {
    printf("Frame: %dx%d\n", frame->meta.w, frame->meta.h);
});

// 启动采集
camera.start();

// 运行
sleep(10);

// 停止采集
camera.stop();
```

### DMA-BUF 零拷贝

```cpp
camera.setFrameCallback([](FramePtr frame) {
    if (frame->type() == Frame::MemoryType::DMABUF) {
        int fd = frame->dmabuf_fd();
        
        // 零拷贝传递给 RGA
        rga_process(fd, frame->meta.w, frame->meta.h);
    }
});
```

### 参数控制

```cpp
// 获取参数
ParamControl param_control(camera_fd);
auto controls = param_control.queryAllControls();

// 设置参数
param_control.setControl(V4L2_CID_BRIGHTNESS, 128);
param_control.setControl(V4L2_CID_CONTRAST, 64);
```

## 线程安全

- CameraController 内部使用独立采集线程
- FramePtr 通过移动语义传递所有权
- 回调函数在采集线程中调用，不要阻塞

## 错误处理

- 使用 V4L2Exception 抛出异常
- 检查返回值处理错误
- 记录错误日志用于调试

## 性能优化

- 使用 DMA-BUF 模式实现零拷贝
- 设置合理的缓冲区数量
- 使用 CPU 亲和性提高性能
- 避免在回调中执行耗时操作

## 相关模块

- [V4L2 参数模块](.V4L2Param_READMEREADME.md) - V4L2 参数控制
- [DMA 模块](.DMA_READMEREADME.md) - DMA-BUF 管理
- [RGA 模块](.RGA_READMEREADME.md) - RGA 图像处理

## 参考资料

- [Linux V4L2 API](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html)
- [Rockchip V4L2 Guide](https://wiki.rockchip.com/)
- [V4L2 视频采集示例](https://github.com/torvalds/linux/tree/master/Documentation/userspace-api/media/v4l)

## 注意事项

1. **设备权限**: 确保有访问 V4L2 设备的权限
2. **格式支持**: 不同摄像头支持的格式可能不同
3. **缓冲区数量**: 根据实际需求设置缓冲区数量
4. **回调阻塞**: 不要在回调中执行耗时操作
5. **内存管理**: Frame 析构时会自动归还缓冲区
6. **异常处理**: 使用 try-catch 捕获 V4L2Exception
7. **线程安全**: FramePtr 不能并发访问
8. **资源清理**: 使用完毕后调用 stop() 清理资源

## 版本历史

- v1.0 - 初始版本，支持基本采集和 DMA-BUF