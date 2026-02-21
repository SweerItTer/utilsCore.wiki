# V4L2 参数模块 API 文档

## 概述

V4L2 参数模块提供 V4L2 设备参数的查询、设置和控制功能，支持参数监控和日志记录。

## 模块组成

### 核心类

| 类 | 文档 | 说明 |
|----|------|------|
| `ParamControl` | [V4L2Param_ParamControl.md](V4L2Param_ParamControl) | V4L2 参数控制器 |
| `ParamProcessor` | [V4L2Param_ParamProcessor.md](V4L2Param_ParamProcessor) | 参数处理器 |
| `ParamLogger` | [V4L2Param_ParamLogger.md](V4L2Param_ParamLogger) | 参数日志 |

## 功能特性

### 参数控制

- 查询 V4L2 设备的所有控制参数
- 设置和获取参数值
- 参数信息缓存
- 参数变更检测

### 参数监控

- 实时监控参数变化
- 参数变更回调
- 重试机制

### 日志记录

- 记录参数变更
- 参数状态日志
- 调试信息

## 使用示例

### 查询所有参数

```cpp
ParamControl param_control(camera_fd);

// 查询所有控制参数
auto controls = param_control.queryAllControls();

for (const auto& ctrl : controls) {
    printf("%s: range=[%d, %d], current=%d\n",
           ctrl.name.c_str(), ctrl.min, ctrl.max, ctrl.current);
}
```

### 设置参数

```cpp
// 设置亮度
if (param_control.setControl(V4L2_CID_BRIGHTNESS, 128)) {
    printf("Brightness set to 128\n");
}

// 设置对比度
if (param_control.setControl(V4L2_CID_CONTRAST, 64)) {
    printf("Contrast set to 64\n");
}
```

### 获取参数

```cpp
int32_t brightness;
if (param_control.getControl(V4L2_CID_BRIGHTNESS, brightness)) {
    printf("Brightness: %d\n", brightness);
}
```

### 获取参数信息

```cpp
// 查询所有控制参数，然后查找特定参数
auto controls = param_control.queryAllControls();
for (const auto& ctrl : controls) {
    if (ctrl.id == V4L2_CID_BRIGHTNESS) {
        printf("Brightness: %s\n", ctrl.name.c_str());
        printf("  Range: [%d, %d]\n", ctrl.min, ctrl.max);
        printf("  Step: %d\n", ctrl.step);
        printf("  Current: %d\n", ctrl.current);
        break;
    }
}
```

### 参数变更检测

```cpp
// 保存旧参数
auto old_controls = param_control.queryAllControls();

// ... 一些操作，可能改变参数 ...

auto new_controls = param_control.queryAllControls();

// 使用静态方法对比参数差异
auto changed_controls = ParamControl::diffParamInfo(old_controls, new_controls);

for (const auto& ctrl : changed_controls) {
    printf("Control %s (id=%u) changed: current=%d\n",
           ctrl.name.c_str(), ctrl.id, ctrl.current);
}
```

## 常见参数

| 参数ID | 参数名称 | 范围 | 默认值 | 说明 |
|--------|---------|------|--------|------|
| `V4L2_CID_BRIGHTNESS` | 亮度 | 0-255 | 128 | 图像亮度 |
| `V4L2_CID_CONTRAST` | 对比度 | 0-255 | 128 | 图像对比度 |
| `V4L2_CID_SATURATION` | 饱和度 | 0-255 | 128 | 图像饱和度 |
| `V4L2_CID_HUE` | 色调 | 0-255 | 128 | 图像色调 |
| `V4L2_CID_EXPOSURE` | 曝光 | - | 自动 | 曝光时间 |
| `V4L2_CID_GAIN` | 增益 | - | 自动 | 模拟增益 |
| `V4L2_CID_AUTO_WHITE_BALANCE` | 自动白平衡 | 0/1 | 1 | 自动白平衡开关 |
| `V4L2_CID_SHARPNESS` | 锐度 | 0-255 | 128 | 图像锐度 |

## 线程安全

- ParamControl 内部没有同步机制，不是线程安全的
- 多线程访问参数控制需要外部同步
- 参数回调在 ParamProcessor 线程中调用

## 错误处理

- 检查所有函数的返回值
- 处理参数不支持的情况
- 处理参数设置失败的情况

## 性能优化

- 使用参数缓存减少查询开销
- 批量操作减少 ioctl 调用
- 合理使用参数变更检测

## 相关模块

- [V4L2 模块](V4L2_README) - V4L2 设备采集
- [CameraController](V4L2_CameraController) - 摄像头控制器

## 参考资料

- [V4L2 Controls](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/control.html)
- [V4L2 Control IDs](https://www.kernel.org/doc/html/latest/userspace-api/media/v4l/vidioc-queryctrl.html)

## 注意事项

1. **设备打开**: 必须先打开 V4L2 设备才能创建 ParamControl
2. **参数范围**: 设置参数时确保值在有效范围内
3. **禁用参数**: 某些参数可能被禁用，检查 flags 标志
4. **刷新缓存**: 参数变更后需要重新调用 `queryAllControls()` 获取最新参数
5. **线程安全**: ParamControl 不是线程安全的，多线程访问时需要外部同步
6. **错误处理**: 检查所有函数的返回值
7. **fd 生命周期**: ParamControl 不负责关闭 fd，调用者负责
8. **回调线程**: 回调函数在 ParamProcessor 线程中调用，不要阻塞

## 版本历史

- v1.0 - 初始版本，支持基本参数控制