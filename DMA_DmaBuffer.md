# DmaBuffer API 文档

## 概述

DmaBuffer 是 utilsCore DMA 模块的核心类,用于封装 DRM dumb buffer 的创建、导入、映射和生命周期管理。它提供了 DMA-BUF 的 RAII 封装,支持零拷贝传输和跨设备共享。

### 职责

- 创建和导入 DMA-BUF
- 管理 DRM dumb buffer 的生命周期
- 提供内存映射接口
- 支持零拷贝传输

### 适用场景

- V4L2 摄像头采集的 DMA-BUF 输出
- DRM 显示的帧缓冲区
- RGA 图像处理的输入/输出
- MPP 编码的输入缓冲区

### 依赖关系

- 依赖: `drm` 模块 (DRM 设备访问)
- 被依赖: `v4l2`, `drm`, `rga`, `mpp` 等模块

---

## 类/结构体分析

### dmaBufferData 结构体

#### 职责与用途

存储 DMA buffer 的元数据信息,包括尺寸、格式、pitch 等。

#### 结构体定义

```cpp
struct dmaBufferData {
    uint32_t handle;    // DRM handle
    uint32_t width;     // 宽度
    uint32_t height;    // 高度
    uint32_t format;    // 像素格式 (DRM_FORMAT_*)
    uint32_t pitch;     // 每行字节数(对齐后)
    uint64_t size;      // 总大小
    uint32_t offset;    // 偏移量(多平面)
    uint32_t channel;   // 通道数
};
```

#### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `handle` | `uint32_t` | DRM dumb buffer 的句柄,由内核分配 |
| `width` | `uint32_t` | 缓冲区的宽度(像素) |
| `height` | `uint32_t` | 缓冲区的高度(像素) |
| `format` | `uint32_t` | 像素格式,使用 DRM_FORMAT_* 宏定义 |
| `pitch` | `uint32_t` | 每行的字节数,可能大于 `width * bpp` 因为对齐 |
| `size` | `uint64_t` | 缓冲区的总字节数 |
| `offset` | `uint32_t` | 多平面格式下的偏移量 |
| `channel` | `uint32_t` | 通道数(1=单平面, 2=双平面等) |

---

### DmaBuffer 类

#### 职责与用途

DmaBuffer 是 DMA-BUF 的 RAII 封装类,负责:
- 通过 DRM dumb buffer 接口创建缓冲区
- 导入外部 DMA-BUF fd
- 管理缓冲区的生命周期
- 提供内存映射接口

#### 禁止的操作

- **禁止拷贝**: 析构函数会释放资源,拷贝会导致双重释放
- **允许移动**: 移动构造和移动赋值可以转移所有权

---

#### 公共 API 方法

##### create() - 创建 DMA-BUF

```cpp
static std::shared_ptr<DmaBuffer> create(
    uint32_t width, 
    uint32_t height, 
    uint32_t format, 
    uint32_t requiredSize, 
    uint32_t offset, 
    uint32_t planeIndex
);

static std::shared_ptr<DmaBuffer> create(
    uint32_t width, 
    uint32_t height, 
    uint32_t format, 
    uint32_t offset, 
    uint32_t planeIndex = 0
);
```

**参数说明**:
- `width` (输入): 缓冲区宽度(像素)
- `height` (输入): 缓冲区高度(像素)
- `format` (输入): 像素格式,如 `DRM_FORMAT_NV12`, `DRM_FORMAT_ARGB8888`
- `requiredSize` (输入): 所需的最小字节数(可选)
- `offset` (输入): 多平面格式的偏移量
- `planeIndex` (输入): 平面索引(0-based)

**返回值**:
- 成功: 返回 `std::shared_ptr<DmaBuffer>`
- 失败: 返回 `nullptr`

**所有权归属**:
- 返回的 `shared_ptr` 持有 DmaBuffer 的所有权
- 调用者负责持有 `shared_ptr`
- 所有 `shared_ptr` 销毁后,缓冲区自动释放

**注意事项**:
1. **必须先初始化 DRM FD**: 调用前必须确保 `DrmDev::fd_ptr` 已初始化
2. **对齐问题**: 内核会强制调整 pitch,代码会自动处理
3. **大小计算**: 不提供 `requiredSize` 时,会根据格式和尺寸自动计算
4. **线程安全**: 使用 `DrmDev::fd_mutex` 保护 DRM ioctl 调用

**使用例程**:
```cpp
/* 注意: 当前代码针对 V4L2 的 NV12 做了妥协
 * NV12虽然是多平面格式, 在 V4L2 内部却采用了连续内存布局
 * 即: [Y][UV] 而不是 plane0: [Y] | plane1: [UV], 因此下文对多平米的处理不包括NV12
 * 这也是为什么在后来的 V4L2-DMABUF -> DRM-fb 的过程里需要手动计算一次偏移的原因...
 */
// 场景1: 创建 NV12 格式缓冲区
auto buf = DmaBuffer::create(1920, 1080, DRM_FORMAT_NV12, 0, 0);
if (buf) {
    printf("Created buffer: %dx%d, pitch=%d, size=%lu\n",
           buf->width(), buf->height(), buf->pitch(), buf->size());
}

// 场景2: 创建 RGBA 格式缓冲区
auto rgba = DmaBuffer::create(1920, 1080, DRM_FORMAT_ARGB8888, 0, 0);

// 场景3: 创建多平面格式的特定平面
auto plane0 = DmaBuffer::create(1920, 1080, DRM_FORMAT_YUV420M, 0, 0);  // Y平面
auto plane1 = DmaBuffer::create(960, 540, DRM_FORMAT_YUV420M, 0, 1);   // U平面
```

---

##### importFromFD() - 导入 DMA-BUF

```cpp
static std::shared_ptr<DmaBuffer> importFromFD(
    int importFd, 
    uint32_t width, 
    uint32_t height, 
    uint32_t format, 
    uint32_t size, 
    uint32_t offset = 0
);
```

**参数说明**:
- `importFd` (输入): 外部 DMA-BUF 的文件描述符
- `width` (输入): 缓冲区宽度(像素)
- `height` (输入): 缓冲区高度(像素)
- `format` (输入): 像素格式
- `size` (输入): 缓冲区大小(字节)
- `offset` (输入): 偏移量

**返回值**:
- 成功: 返回 `std::shared_ptr<DmaBuffer>`
- 失败: 返回 `nullptr`

**所有权归属**:
- DmaBuffer **不拥有** `importFd` 的所有权
- 调用者负责关闭 `importFd`
- DmaBuffer 只拥有导入的 DRM handle

**注意事项**:
1. **FD 不关闭**: 导入的 fd 不会被 DmaBuffer 关闭(`isimport_ = true`)
2. **多平面处理**: 对于多平面格式, 通常需要提供具体的 plane 的 fd
3. **跨设备共享**: 支持从 V4L2、RGA 等设备导入 DMA-BUF

**使用例程**:
```cpp
// 从 V4L2 导入 DMA-BUF
int v4l2_fd = ...;  // 从 V4L2 获取的 DMA-BUF fd
auto buf = DmaBuffer::importFromFD(v4l2_fd, 1920, 1080, DRM_FORMAT_NV12, size);

// 使用后需要手动关闭 V4L2 的 fd
if (buf) {
    // 使用 buffer...
}
close(v4l2_fd);  // 调用者负责关闭原始 fd
```

---

##### fd() - 获取文件描述符

```cpp
const int fd() const noexcept;
```

**参数说明**: 无

**返回值**: DMA-BUF 的文件描述符

**所有权归属**: 只读访问,不转移所有权

**注意事项**:
- 返回的 fd 可以跨进程/设备共享
- fd 由 DmaBuffer 管理,不要手动关闭

**使用例程**:
```cpp
auto buf = DmaBuffer::create(1920, 1080, DRM_FORMAT_NV12, 0, 0);
int dma_fd = buf->fd();

// 将 fd 传递给其他硬件模块
rga_process(dma_fd, ...);
```

---

##### handle() - 获取 DRM handle

```cpp
const uint32_t handle() const noexcept;
```

**参数说明**: 无

**返回值**: DRM dumb buffer 的句柄

**所有权归属**: 只读访问,不转移所有权

**注意事项**:
- handle 是 DRM 内部使用的标识符
- 通常不需要直接使用,由 DmaBuffer 管理

---

##### width() / height() - 获取尺寸

```cpp
const uint32_t width() const noexcept;
const uint32_t height() const noexcept;
```

**参数说明**: 无

**返回值**: 缓冲区的宽度和高度(像素)

**所有权归属**: 只读访问,不转移所有权

---

##### format() - 获取格式

```cpp
const uint32_t format() const noexcept;
```

**参数说明**: 无

**返回值**: 像素格式 (DRM_FORMAT_*)

**所有权归属**: 只读访问,不转移所有权

---

##### pitch() - 获取行字节数

```cpp
const uint32_t pitch() const noexcept;
```

**参数说明**: 无

**返回值**: 每行的字节数(可能包含填充)

**所有权归属**: 只读访问,不转移所有权

**注意事项**:
- pitch 可能大于 `width * bpp` 因为对齐
- 使用 pitch 计算每行的起始地址,不要简单乘以 width

**使用例程**:
```cpp
auto buf = DmaBuffer::create(1920, 1080, DRM_FORMAT_NV12, 0, 0);
uint32_t pitch = buf->pitch();

// 访问第 y 行的数据
uint8_t* data = buf->map();
uint8_t* row_y = data + y * pitch;  // 正确
// uint8_t* row_y = data + y * width * bpp;  // 错误
```

---

##### size() - 获取总大小

```cpp
const uint32_t size() const noexcept;
```

**参数说明**: 无

**返回值**: 缓冲区的总字节数

**所有权归属**: 只读访问,不转移所有权

---

##### offset() - 获取偏移量

```cpp
const uint32_t offset() const noexcept;
```

**参数说明**: 无

**返回值**: 多平面格式下的偏移量

**所有权归属**: 只读访问,不转移所有权

---

##### channel() - 获取通道数

```cpp
const uint32_t channel() const noexcept;
```

**参数说明**: 无

**返回值**: 通道数(1=单平面, 2=双平面等)

**所有权归属**: 只读访问,不转移所有权

---

##### map() - 映射内存

```cpp
uint8_t* map();
```

**参数说明**: 无

**返回值**: 
- 成功: 返回映射后的内存指针
- 失败: 返回 `nullptr`

**所有权归属**:
- 返回的指针由 DmaBuffer 管理
- 必须调用 `unmap()` 释放映射

**注意事项**:
1. **重复映射**: 多次调用 `map()` 只映射一次,返回相同的指针
2. **线程安全**: 映射操作受 `DrmDev::fd_mutex` 保护
3. **使用 RAII**: 推荐使用 `scopedMap()` 自动管理映射生命周期

**使用例程**:
```cpp
auto buf = DmaBuffer::create(1920, 1080, DRM_FORMAT_ARGB8888, 0, 0);
uint8_t* data = buf->map();
if (data) {
    // 写入数据
    memset(data, 0xFF, buf->size());
    buf->unmap();
}
```

---

##### unmap() - 解除映射

```cpp
void unmap();
```

**参数说明**: 无

**返回值**: 无

**所有权归属**: 释放映射,不释放缓冲区本身

**注意事项**:
- 必须在 `map()` 成功后调用
- 多次调用 `unmap()` 是安全的
- 推荐使用 `scopedMap()` 自动管理

---

##### scopedMap() - RAII 映射

```cpp
MappedView scopedMap();
```

**参数说明**: 无

**返回值**: `MappedView` 对象

**所有权归属**: `MappedView` 对象持有映射的所有权

**注意事项**:
- `MappedView` 析构时自动调用 `unmap()`
- 推荐使用而不是手动 `map()/unmap()`

**使用例程**:
```cpp
auto buf = DmaBuffer::create(1920, 1080, DRM_FORMAT_ARGB8888, 0, 0);
{
    auto view = buf->scopedMap();  // RAII 自动管理
    memset(view.get(), 0xFF, buf->size());
}  // 自动 unmap

// view 已释放,buffer 仍然有效
```

---

#### MappedView 类

##### 职责与用途

RAII 封装,自动管理 DMA-BUF 的映射生命周期。

##### 方法

```cpp
uint8_t* get();              // 获取映射指针
operator uint8_t*();         // 隐式转换为指针
~MappedView();              // 析构时自动 unmap
```

**所有权归属**:
- 持有映射的所有权
- 禁止拷贝,允许移动

**使用例程**:
```cpp
auto view = buf->scopedMap();
uint8_t* data = view.get();
// 或直接使用
uint8_t* data = view;
```

---

## 所有权规则总结

| 资源 | 创建者 | 拥有者 | 释放方式 | 线程保护 |
|------|--------|--------|---------|---------|
| DRM handle | DmaBuffer | DmaBuffer | `~DmaBuffer()` → `cleanup()` | `DrmDev::fd_mutex` |
| Prime FD | DmaBuffer | DmaBuffer | `~DmaBuffer()` → `close()` | - |
| 导入的 FD | 外部 | 外部调用者 | 外部调用者 `close()` | - |
| 映射指针 | `map()` | `MappedView` | `~MappedView()` → `unmap()` | `DrmDev::fd_mutex` |

### 所有权传递规则

```
创建流:
DmaBuffer::create() → 返回 shared_ptr → 调用者持有

导入流:
外部 FD → DmaBuffer::importFromFD() → DmaBuffer 持有 handle,外部持有 FD

映射流:
map() → 返回指针 → 必须调用 unmap()
scopedMap() → 返回 MappedView → 自动 unmap()
```

---

## 线程安全说明

### 同步机制

1. **DRM ioctl 调用**: 使用 `DrmDev::fd_mutex` 全局互斥锁保护
2. **映射状态**: `mappedPtr_` 只在 `map()/unmap()` 中修改,本身不是线程安全的
3. **共享指针**: `std::shared_ptr` 本身是线程安全的

### 线程安全建议

- 多个线程可以同时持有同一个 `DmaBuffer` 的 `shared_ptr`
- 多个线程同时调用 `map()` 是安全的(受 mutex 保护)
- 多个线程同时访问映射后的数据需要额外的同步机制
- 推荐使用 `scopedMap()` 避免手动管理映射生命周期

---

## 典型使用场景

### 场景 1: 创建并使用 DMA-BUF

```cpp
// 创建 RGBA 格式缓冲区
auto buf = DmaBuffer::create(1920, 1080, DRM_FORMAT_ARGB8888, 0, 0);
if (!buf) {
    fprintf(stderr, "Failed to create buffer\n");
    return -1;
}

// 使用 RAII 映射
{
    auto view = buf->scopedMap();
    uint8_t* data = view.get();
    
    // 写入红色
    for (int y = 0; y < buf->height(); y++) {
        for (int x = 0; x < buf->width(); x++) {
            uint8_t* pixel = data + y * buf->pitch() + x * 4;
            pixel[0] = 0xFF;  // R
            pixel[1] = 0x00;  // G
            pixel[2] = 0x00;  // B
            pixel[3] = 0xFF;  // A
        }
    }
}  // 自动 unmap

// buffer 仍然有效,可以传递给其他模块
int fd = buf->fd();
drm_display(fd, ...);
```

### 场景 2: 从 V4L2 导入 DMA-BUF

```cpp
// 从 V4L2 获取 DMA-BUF fd
int v4l2_fd = v4l2_get_dmabuf_fd();

// 导入到 DmaBuffer
auto buf = DmaBuffer::importFromFD(v4l2_fd, 1920, 1080, 
                                    DRM_FORMAT_NV12, size);

if (buf) {
    // 使用 buffer
    rga_process(buf->fd(), ...);
}

// 关闭 V4L2 的 fd
close(v4l2_fd);
```

### 场景 3: 多线程共享 DMA-BUF

```cpp
// 主线程创建 buffer
auto buf = DmaBuffer::create(1920, 1080, DRM_FORMAT_NV12, 0, 0);

// 传递给多个线程
std::vector<std::thread> threads;
for (int i = 0; i < 4; i++) {
    threads.emplace_back([buf]() {
        // 每个线程都可以安全地持有 shared_ptr
        int fd = buf->fd();
        
        // 使用 buffer
        process_in_thread(fd);
    });
}

// 等待所有线程完成
for (auto& t : threads) {
    t.join();
}

// buf 析构时自动释放
```

---

## 注意事项

1. **必须先初始化 DRM FD**: 调用任何 create/import 方法前必须确保 `DrmDev::fd_ptr` 已初始化
2. **Pitch 对齐问题**: 内核会强制调整大小,使用 `pitch()` 而不是简单计算
3. **导入 FD 不关闭**: 导入的外部 fd 不会被 DmaBuffer 关闭
4. **禁止拷贝**: DmaBuffer 禁止拷贝,只能移动
5. **映射状态管理**: 多次调用 `map()` 只映射一次,需要调用 `unmap()` 才能释放
6. **多平面格式**: NV12 等格式在 RK3568 上通常物理内存连续,只需 plane 0 的 fd
7. **RAII 优先**: 推荐使用 `scopedMap()` 而不是手动 `map()/unmap()`
8. **线程安全**: 共享 `shared_ptr` 是安全的,但访问映射数据需要额外同步

---

## 相关文档

- [DRM 模块](.DRM_READMEREADME.md) - DRM 显示管理
- [V4L2 模块](.V4L2_READMEREADME.md) - 摄像头采集
- [RGA 模块](.RGA_READMEREADME.md) - 图像处理
- [SharedBufferState](.Utils_READMEsharedbufferstate_wiki.md) - 共享缓冲区状态