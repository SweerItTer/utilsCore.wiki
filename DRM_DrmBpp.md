# DrmBpp API 文档

## 概述

DrmBpp 是 utilsCore DRM 模块的工具类，提供 DRM 格式和 BPP（Bits Per Pixel）计算功能。

### 职责

- DRM 格式定义
- BPP 计算和映射
- 平面格式信息查询
- 格式转换工具

### 适用场景

- 显示格式计算
- 内存大小计算
- 格式验证
- V4L2 到 DRM 格式转换

### 依赖关系

- 依赖: DRM 库
- 被依赖: DrmLayer、PlanesCompositor 等模块

---

## 格式定义

### DRM 格式宏

```cpp
// DRM 格式定义（DRM_FORMAT_*）
#define DRM_FORMAT_ARGB8888    0x34325241
#define DRM_FORMAT_XRGB8888    0x34325258
#define DRM_FORMAT_ABGR8888    0x34324241
#define DRM_FORMAT_XBGR8888    0x34324258
#define DRM_FORMAT_RGBA8888    0x34324152
#define DRM_FORMAT_RGBX8888    0x34325852
#define DRM_FORMAT_BGRA8888    0x34324742
#define DRM_FORMAT_BGRX8888    0x34325842
#define DRM_FORMAT_RGB565      0x36314752
#define DRM_FORMAT_BGR565      0x36314742
#define DRM_FORMAT_NV12        0x3231564e
#define DRM_FORMAT_NV21        0x3132564e
#define DRM_FORMAT_YUV420      0x20325559
```

---

## PlaneRatio 结构体

### 结构体定义

```cpp
struct PlaneRatio {
    float w; // width factor
    float h; // height factor
    PlaneRatio(float w_, float h_) : w(w_), h(h_) {}
};
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `w` | `float` | 宽度因子 |
| `h` | `float` | 高度因子 |

---

## PlaneFormatInfo 结构体

### 结构体定义

```cpp
struct PlaneFormatInfo {
    std::vector<PlaneRatio> planes;

    PlaneRatio operator()(size_t idx) const {
        if (idx >= planes.size()) throw std::out_of_range("Invalid plane index");
        return planes[idx];
    }
    
    size_t planeCount() const { return planes.size(); }
};
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `planes` | `std::vector<PlaneRatio>` | 平面比例信息列表 |

---

## 静态方法

### calculate_bpp() - 计算 BPP

```cpp
static uint32_t calculate_bpp(uint32_t format);
```

**参数说明**:
- `format` (输入): DRM 格式

**返回值**: 每像素位数

**所有权归属**: 
- 无所有权转移

**注意事项**:
1. 返回格式对应的 BPP
2. 不支持的格式返回 0

**使用例程**:
```cpp
uint32_t bpp = DrmBpp::calculate_bpp(DRM_FORMAT_ARGB8888);
printf("BPP: %u\n", bpp);  // 输出: 32
```

---

### getPlaneInfo() - 获取平面信息

```cpp
static PlaneFormatInfo getPlaneInfo(uint32_t format);
```

**参数说明**:
- `format` (输入): DRM 格式

**返回值**: 平面格式信息

**所有权归属**: 
- 返回值由调用者持有

**注意事项**:
1. 返回格式的平面信息
2. 不支持的格式返回默认单平面信息

**使用例程**:
```cpp
auto info = DrmBpp::getPlaneInfo(DRM_FORMAT_NV12);

printf("Planes: %zu\n", info.planeCount());

for (size_t i = 0; i < info.planeCount(); ++i) {
    auto ratio = info(i);
    printf("Plane %zu: w_factor=%.2f, h_factor=%.2f\n", i, ratio.w, ratio.h);
}
```

---

### convertV4L2ToDrmFormat() - 转换 V4L2 到 DRM 格式

```cpp
static uint32_t convertV4L2ToDrmFormat(uint32_t v4l2_format);
```

**参数说明**:
- `v4l2_format` (输入): V4L2 格式

**返回值**: DRM 格式

**所有权归属**: 
- 无所有权转移

**注意事项**:
1. 转换 V4L2 格式到 DRM 格式
2. 不支持的格式返回 0

**使用例程**:
```cpp
uint32_t v4l2_fmt = V4L2_PIX_FMT_NV12;
uint32_t drm_fmt = DrmBpp::convertV4L2ToDrmFormat(v4l2_fmt);

printf("DRM format: 0x%x\n", drm_fmt);
```

---

## 典型使用场景

```cpp
static std::string getFormatName(uint32_t format);
```

**参数说明**:
- `format` (输入): DRM 格式

**返回值**: 格式名称

**所有权归属**: 
- 返回字符串由调用者持有

**注意事项**:
1. 返回格式的字符串名称
2. 不支持的格式返回 "UNKNOWN"

**使用例程**:
```cpp
std::string name = DrmBpp::getFormatName(DRM_FORMAT_ARGB8888);
printf("Format name: %s\n", name.c_str());  // 输出: ARGB8888
```

---

## 典型使用场景

### 场景 1: 计算 BPP

```cpp
uint32_t format = DRM_FORMAT_ARGB8888;
uint32_t bpp = DrmBpp::calculate_bpp(format);

printf("BPP: %u\n", bpp);  // 输出: 32
```

### 场景 2: 计算内存大小

```cpp
uint32_t width = 1920;
uint32_t height = 1080;
uint32_t format = DRM_FORMAT_ARGB8888;

uint32_t bpp = DrmBpp::calculate_bpp(format);
uint32_t size = width * height * bpp / 8;

printf("Memory size: %u bytes\n", size);
```

### 场景 3: 获取平面信息

```cpp
uint32_t format = DRM_FORMAT_NV12;

auto info = DrmBpp::getPlaneInfo(format);

printf("Planes: %zu\n", info.planeCount());

for (size_t i = 0; i < info.planeCount(); ++i) {
    auto ratio = info(i);
    printf("Plane %zu: w_factor=%.2f, h_factor=%.2f\n", i, ratio.w, ratio.h);
}
```

### 场景 4: 格式转换

```cpp
// V4L2 到 DRM
uint32_t v4l2_fmt = V4L2_PIX_FMT_NV12;
uint32_t drm_fmt = DrmBpp::convertV4L2ToDrmFormat(v4l2_fmt);

printf("DRM format: 0x%x\n", drm_fmt);
```

---

## 常见格式 BPP

| 格式 | BPP | 说明 |
|------|-----|------|
| DRM_FORMAT_ARGB8888 | 32 | 8 位 RGBA |
| DRM_FORMAT_XRGB8888 | 32 | 8 位 RGBX |
| DRM_FORMAT_RGB565 | 16 | 5-6-5 RGB |
| DRM_FORMAT_NV12 | 12 | YUV 420 |
| DRM_FORMAT_YUV420 | 12 | YUV 420 |

---

## 注意事项

1. **格式限制**: 硬件可能不支持所有格式
2. **内存对齐**: 注意内存对齐要求
3. **平面数量**: 不同格式平面数量不同
4. **跨度计算**: 跨度需要考虑对齐
5. **字节序**: 注意字节序转换
6. **格式转换**: 不是所有格式都能转换
7. **BPP 计算**: 某些格式的 BPP 可能是小数
8. **性能**: 频繁计算可能影响性能

---

## 相关文档

- [DrmLayer](./drmlayer_wiki.md) - DRM 图层
- [PlanesCompositor](./planescompositor_wiki.md) - 平面合成器
- [RGA FormatTool](.RGA_READMEformattool_wiki.md) - RGA 格式工具
- [DRM 模块总览](./README.md)

## 参考资料

- [DRM Format](https://www.kernel.org/doc/html/latest/gpu/drm-kms.html#format-propagation)
- [V4L2 Format](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/v4l2.html)
- [YUV Formats](https://www.fourcc.org/yuv.php)

## 版本历史

- v1.0 - 初始版本，支持基本格式和 BPP 计算