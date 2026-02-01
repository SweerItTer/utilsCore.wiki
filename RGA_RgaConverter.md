# RgaConverter API 文档

## 概述

RgaConverter 是 utilsCore RGA 模块的核心类，封装 Rockchip RGA（2D 图形加速器）硬件功能，提供格式转换、缩放、填充等图像处理操作。

### 职责

- 封装 Rockchip RGA 硬件加速接口
- 提供格式转换（YUV ↔ RGB）
- 提供图像缩放
- 提供图像填充
- 提供综合图像处理
- 支持零拷贝的 DMA-BUF 操作

### 适用场景

- YUV 到 RGB 格式转换
- 图像缩放和裁剪
- 图像填充和背景色设置
- 硬件加速的图像处理流水线

### 依赖关系

- 依赖: Rockchip RGA SDK (librga)
- 被依赖: RgaProcessor, VisionPipeline, RecordPipeline 等上层模块

---

## 类分析

### RgaConverter 类

#### 职责与用途

RgaConverter 是 RGA 硬件的封装类，提供：
- 单例模式全局唯一实例
- 多种图像处理操作
- DMA-BUF 零拷贝支持
- 自动初始化和清理

#### 设计模式

- **单例模式**: 全局唯一实例
- **RAII**: 自动初始化和清理 RGA 资源

---

## RgaParams 结构体

### 职责与用途

RgaParams 封装 RGA 处理的参数。

### 结构体定义

```cpp
struct RgaParams {
    rga_buffer_t &src;      // 源缓冲区
    im_rect &src_rect;      // 源矩形区域
    rga_buffer_t &dst;      // 目标缓冲区
    im_rect &dst_rect;      // 目标矩形区域
};
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `src` | `rga_buffer_t&` | 源图像缓冲区（RGA 格式） |
| `src_rect` | `im_rect&` | 源图像的矩形区域（x, y, width, height） |
| `dst` | `rga_buffer_t&` | 目标图像缓冲区（RGA 格式） |
| `dst_rect` | `im_rect&` | 目标图像的矩形区域（x, y, width, height） |

---

## 公共 API 方法

### instance() - 获取单例

```cpp
static RgaConverter& instance();
```

**参数说明**: 无

**返回值**: RgaConverter 单例引用

**所有权归属**: 只读访问，不转移所有权

**注意事项**:
- 全局唯一实例
- 第一次调用时自动初始化 RGA
- 使用 `deinit()` 清理资源

---

### deinit() - 清理资源

```cpp
void deinit();
```

**参数说明**: 无

**返回值**: 无

**所有权归属**: 无

**注意事项**:
- 清理 RGA 资源
- 通常在程序退出时调用

---

### FormatTransform() - 格式转换

```cpp
IM_STATUS FormatTransform(RgaParams& params);
```

**参数说明**:
- `params` (输入/输出): RGA 处理参数

**返回值**: 
- `IM_STATUS_SUCCESS`: 成功
- 其他值: 失败（见 `imStrError()`）

**所有权归属**: 
- 输入和输出缓冲区由调用者提供
- RgaConverter 不持有缓冲区所有权

**注意事项**:
1. `params.dst.format` 必须与 `params.src.format` 不同
2. 支持的格式：YUV420SP, YUV420P, RGB888, RGBA8888 等
3. DMA-BUF 模式下可以实现零拷贝
4. 使用 DMABUF 时，RGA 输出 DRM_FORMAT_RGBA8888（RGBA 顺序）
5. OpenGL 使用 RGBA8888 时应使用 DRM_FORMAT_ABGR8888（ABGR 顺序）

**使用例程**:
```cpp
// 准备源和目标缓冲区
rga_buffer_t src = wrapbuffer_fd(fd_src, 1920, 1080, RK_FORMAT_YCbCr_420_SP);
rga_buffer_t dst = wrapbuffer_fd(fd_dst, 1920, 1080, RK_FORMAT_RGBA_8888);

im_rect src_rect = {0, 0, 1920, 1080};
im_rect dst_rect = {0, 0, 1920, 1080};

RgaConverter::RgaParams params = {src, src_rect, dst, dst_rect};

// 执行格式转换 (NV12 → RGBA)
IM_STATUS ret = RgaConverter::instance().FormatTransform(params);
if (ret != IM_STATUS_SUCCESS) {
    fprintf(stderr, "FormatTransform failed: %s\n", imStrError(ret));
}
```

---

### ImageResize() - 图像缩放

```cpp
IM_STATUS ImageResize(RgaParams& params);
```

**参数说明**:
- `params` (输入/输出): RGA 处理参数

**返回值**: 
- `IM_STATUS_SUCCESS`: 成功
- 其他值: 失败

**所有权归属**: 
- 输入和输出缓冲区由调用者提供

**注意事项**:
1. 通过 `dst_rect` 设置目标宽度和高度
2. 支持任意比例缩放
3. 源和目标格式必须相同

**使用例程**:
```cpp
// 缩放 1920x1080 → 640x480
rga_buffer_t src = wrapbuffer_fd(fd_src, 1920, 1080, RK_FORMAT_RGBA_8888);
rga_buffer_t dst = wrapbuffer_fd(fd_dst, 640, 480, RK_FORMAT_RGBA_8888);

im_rect src_rect = {0, 0, 1920, 1080};
im_rect dst_rect = {0, 0, 640, 480};

RgaConverter::RgaParams params = {src, src_rect, dst, dst_rect};

IM_STATUS ret = RgaConverter::instance().ImageResize(params);
```

---

### ImageFill() - 图像填充

```cpp
IM_STATUS ImageFill(rga_buffer_t& dst_buffer, im_rect& dst_rect, char color);
```

**参数说明**:
- `dst_buffer` (输入): 目标 RGA buffer
- `dst_rect` (输入): 目标矩形区域
- `color` (输入): 填充颜色

**返回值**: 
- `IM_STATUS_SUCCESS`: 成功
- 其他值: 失败

**所有权归属**: 
- 目标缓冲区由调用者提供

**注意事项**:
1. 在目标 buffer 的指定矩形区域内填充指定颜色
2. 填充颜色的解释方式取决于 `dst_buffer.format`：
   - RGBA8888 格式下，color 通常代表一个 32 位值 (0xAARRGGBB)
   - YUV 格式下，color 通常只设置 Y 分量或由内部解释

**使用例程**:
```cpp
// 填充黑色背景
rga_buffer_t dst = wrapbuffer_fd(fd_dst, 1920, 1080, RK_FORMAT_RGBA_8888);
im_rect dst_rect = {0, 0, 1920, 1080};

IM_STATUS ret = RgaConverter::instance().ImageFill(dst, dst_rect, 0xFF000000);
```

---

### ImageProcess() - 综合图像处理

```cpp
IM_STATUS ImageProcess(RgaParams& params, rga_buffer_t pat = {}, im_rect prect = {}, int usage = 0);
```

**参数说明**:
- `params` (输入): RgaParams 结构体
- `pat` (输入, 可选): 目标填充缓冲区，用于指定输出占位或背景
- `prect` (输入, 可选): 裁剪矩形区域，对 dst 的输出区域进一步裁剪
- `usage` (输入, 可选): 使用标志，控制 RGA buffer 的访问方式或缓存策略

**返回值**: 
- `IM_STATUS_SUCCESS`: 成功
- 其他值: 失败

**所有权归属**: 
- 输入和输出缓冲区由调用者提供

**注意事项**:
1. 将 src 指定矩形区域经过缩放、旋转等处理后写入 dst 指定矩形位置
2. 仅使用 dst 相关缓冲区信息来输出结果
3. src 缓冲区和矩形仅被读取
4. pat 与 prect 可用于复杂场景，例如局部填充或 ROI 处理

**使用例程**:
```cpp
// 复杂图像处理
rga_buffer_t src = wrapbuffer_fd(fd_src, 1920, 1080, RK_FORMAT_YCbCr_420_SP);
rga_buffer_t dst = wrapbuffer_fd(fd_dst, 1920, 1080, RK_FORMAT_RGBA_8888);
rga_buffer_t pat = wrapbuffer_fd(fd_pat, 1920, 1080, RK_FORMAT_RGBA_8888);

im_rect src_rect = {0, 0, 1920, 1080};
im_rect dst_rect = {0, 0, 1920, 1080};
im_rect prect = {100, 100, 1720, 880};

RgaConverter::RgaParams params = {src, src_rect, dst, dst_rect};

IM_STATUS ret = RgaConverter::instance().ImageProcess(params, pat, prect, 0);
```

---

## 典型使用场景

### 场景 1: RecordPipeline 中的格式转换

```cpp
// src/pipeline/recordPipeline.cpp:153-166
void RecordPipeline::Impl::processFrame(FramePtr frameSnapshot) {
    // 准备源和目标缓冲区
    rga_buffer_t src = wrapbuffer_fd(dmaSrc->fd(), dmaSrc->width(), 
                                dmaSrc->height(), convertDRMtoRGAFormat(dmaSrc->format()));
    rga_buffer_t dst = wrapbuffer_fd(slotDma->fd(), slotDma->width(), 
                                slotDma->height(), convertDRMtoRGAFormat(slotDma->format()));
    
    im_rect srcR{0, 0, static_cast<int>(dmaSrc->width()), static_cast<int>(dmaSrc->height())};
    im_rect dstR{0, 0, static_cast<int>(slotDma->pitch()), static_cast<int>(slotDma->height())};
    
    RgaConverter::RgaParams param{src, srcR, dst, dstR};
    
    // 执行缩放
    if (RgaConverter::instance().ImageResize(param) != IM_STATUS_SUCCESS) {
        fprintf(stderr, "[VisionPipeline][ERROR] RGA-copy failed.\n");
        return;
    }
}
```

### 场景 2: NV12 转 RGBA

```cpp
// V4L2 输出 NV12 → OpenGL 需要 RGBA
rga_buffer_t src = wrapbuffer_fd(fd_nv12, 1920, 1080, RK_FORMAT_YCbCr_420_SP);
rga_buffer_t dst = wrapbuffer_fd(fd_rgba, 1920, 1080, RK_FORMAT_RGBA_8888);

im_rect rect = {0, 0, 1920, 1080};
RgaConverter::RgaParams params = {src, rect, dst, rect};

RgaConverter::instance().FormatTransform(params);
```

---

## 注意事项

1. **格式映射**: V4L2 格式需要转换为 RGA 格式
2. **RGBA 顺序**: DMA-BUF 模式下，RGA 输出 RGBA8888（RGBA 顺序），OpenGL 需要 ABGR8888
3. **多平面格式**: NV12 等多平面格式通常只需要 plane 0 的 fd
4. **零拷贝**: 使用 DMA-BUF 实现零拷贝传输
5. **性能优化**: RGA 硬件加速，减少 CPU 负载
6. **初始化**: 第一次调用 instance() 时自动初始化
7. **资源清理**: 程序退出时调用 deinit()

---

## 相关文档

- [RgaProcessor](./rgaprocessor_wiki.md) - RGA 处理流水线
- [FormatTool](./formattool_wiki.md) - 格式转换工具
- [DmaBuffer](.DMA_READMEdmabuffer_wiki.md) - DMA-BUF 缓冲区
- [RGA 模块总览](./README.md)

---

## 参考资料

- [RK3568 RGA 用户指南](https://github.com/rockchip-linux/rknn-toolkit2)
- [librga](https://github.com/airockchip/librga)
- [Rockchip RGA 文档](https://github.com/airockchip/librga/wiki)