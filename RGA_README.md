# RGA 模块 API 文档

## 概述

RGA 模块提供 Rockchip RGA（2D 图形加速器）硬件的封装，支持格式转换、缩放、填充等图像处理操作。

## 模块组成

### 核心类

| 类 | 文档 | 说明 |
|----|------|------|
| `RgaConverter` | [rgaconverter_wiki.md](./rgaconverter_wiki.md) | RGA 转换器（单例） |
| `RgaProcessor` | [rgaprocessor_wiki.md](./rgaprocessor_wiki.md) | RGA 处理流水线 |

### 工具类

| 类 | 文档 | 说明 |
|----|------|------|
| `FormatTool` | [formattool_wiki.md](./formattool_wiki.md) | RGA/DRM/V4L2 格式映射 |

## 功能特性

### 图像处理

- 格式转换（YUV ↔ RGB）
- 图像缩放
- 图像填充
- 通用图像处理

### 硬件加速

- Rockchip RGA 硬件加速
- DMA-BUF 零拷贝支持
- 高性能图像处理

### 格式支持

- YUV420SP, YUV420P 等 YUV 格式
- RGB565, RGB888, RGBA8888 等 RGB 格式
- 多平面格式支持

## 数据流

### 处理流程

```
输入缓冲区 → RgaConverter → 输出缓冲区 → 显示/保存
```

### 零拷贝流程

```
V4L2 DMA-BUF → RGA 处理 → DRM DMA-BUF → 显示
```

## 使用示例

### 基本格式转换

```cpp
// 准备源和目标缓冲区
rga_buffer_t src = wrapbuffer_fd(v4l2_fd, 1920, 1080, RK_FORMAT_YCbCr_420_SP);
rga_buffer_t dst = wrapbuffer_fd(drm_fd, 1920, 1080, RK_FORMAT_RGBA_8888);

im_rect rect = {0, 0, 1920, 1080};

RgaConverter::RgaParams params = {src, rect, dst, rect};

// 执行格式转换
IM_STATUS ret = RgaConverter::instance().FormatTransform(params);
if (ret != IM_STATUS_SUCCESS) {
    fprintf(stderr, "FormatTransform failed: %s\n", imStrError(ret));
}
```

### 图像缩放

```cpp
// 1920x1080 → 1280x720
rga_buffer_t src = wrapbuffer_fd(src_fd, 1920, 1080, RK_FORMAT_YCbCr_420_SP);
rga_buffer_t dst = wrapbuffer_fd(dst_fd, 1280, 720, RK_FORMAT_RGBA_8888);

im_rect src_rect = {0, 0, 1920, 1080};
im_rect dst_rect = {0, 0, 1280, 720};

RgaConverter::instance().ImageResize({src, src_rect, dst, dst_rect});
```

### 背景填充

```cpp
// 填充灰色背景
rga_buffer_t dst = wrapbuffer_fd(drm_fd, 1920, 1080, RK_FORMAT_RGBA_8888);
im_rect fill_rect = {0, 0, 1920, 1080};

RgaConverter::instance().ImageFill(dst, fill_rect, 114);
```

### 使用 RgaProcessor

```cpp
// 配置 RgaProcessor
RgaProcessor::Config cfg;
cfg.width = 1920;
cfg.height = 1080;
cfg.src_format = RK_FORMAT_YCbCr_420_SP;
cfg.dst_format = RK_FORMAT_RGBA_8888;
cfg.buffer_count = 4;

RgaProcessor rga_processor(cfg);

// 处理帧
auto src = get_v4l2_buffer();
auto dst = rga_processor.dump();

if (dst) {
    IM_STATUS ret = rga_processor.process(*src, *dst);
    if (ret == IM_STATUS_SUCCESS) {
        display(dst);
    }
    
    rga_processor.releaseBuffer(dst);
}
```

### 格式转换

```cpp
// V4L2 格式转 RGA 格式
uint32_t v4l2_fmt = V4L2_PIX_FMT_NV12;
uint32_t drm_fmt = FormatTool::v4l2ToDrm(v4l2_fmt);
uint32_t rga_fmt = FormatTool::drmToRga(drm_fmt);

// 使用 RGA 格式
rga_buffer_t buffer = wrapbuffer_fd(fd, 1920, 1080, rga_fmt);
```

## 字节序说明

### 不同模块的字节序

| 模块 | RGBA 格式字节序 | DRM 格式 |
|------|---------------|---------|
| RGA | [R][G][B][A] | DRM_FORMAT_RGBA8888 |
| DRM | [R][G][B][A] | DRM_FORMAT_RGBA8888 |
| OpenGL | [A][B][G][R] | DRM_FORMAT_ABGR8888 |
| V4L2 | [R][G][B][A] | V4L2_PIX_FMT_RGBA32 |

### 字节序转换建议

1. **RGA 输出到 DRM**: 使用 `DRM_FORMAT_RGBA8888`
2. **RGA 输出到 OpenGL**: 使用 `DRM_FORMAT_ABGR8888`
3. **V4L2 输入到 RGA**: 使用 `V4L2_PIX_FMT_RGBA32`

## 线程安全

- RgaConverter 是单例模式，线程安全
- RgaProcessor 内部使用互斥锁保护缓冲池
- RGA 硬件操作本身是线程安全的

## 性能优化

- 使用 DMA-BUF 实现零拷贝
- 使用对象池管理缓冲区
- 合理设置缓冲区数量
- 批量处理减少提交次数

## 错误处理

- 检查 IM_STATUS 返回值
- 使用 imStrError() 获取错误信息
- 处理格式不支持的情况

## 相关模块

- [V4L2 模块](.V4L2_READMEREADME.md) - V4L2 设备采集
- [DRM 模块](.DRM_READMEREADME.md) - DRM 显示
- [DMA 模块](.DMA_READMEREADME.md) - DMA-BUF 管理

## 参考资料

- [Rockchip RGA Guide](https://github.com/airockchip/librga)
- [librga API 文档](https://github.com/airockchip/librga)
- [RK3568 RGA 限制](https://wiki.rockchip.com/)

## 注意事项

1. **格式支持**: 检查平台支持的格式
2. **对齐要求**: RGA 要求宽度是 4 的倍数，高度是 2 的倍数
3. **字节序**: 注意不同模块的字节序差异
4. **缓冲区管理**: 使用 RgaProcessor 管理缓冲区
5. **错误处理**: 检查所有返回值
6. **单例模式**: RgaConverter 是单例，第一次调用时初始化
7. **资源清理**: 使用完毕后调用 deinit() 清理资源
8. **性能**: RGA 操作是同步的，不会阻塞

## 版本历史

- v1.0 - 初始版本，支持基本图像处理