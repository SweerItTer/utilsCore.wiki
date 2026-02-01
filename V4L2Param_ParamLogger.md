# ParamLogger API 文档

## 概述

ParamLogger 是 utilsCore V4L2 参数模块的工具类，提供简单的参数变化日志记录功能。

### 职责

- 记录参数变化

### 适用场景

- 参数调试
- 参数监控

### 依赖关系

- 依赖: 标准库
- 被依赖: ParamProcessor 等模块

---

## 静态方法

### setEnabled() - 设置日志启用状态

```cpp
static void setEnabled(bool enable);
```

**参数说明**:
- `enable` (输入): 是否启用日志

**返回值**: 无

**所有权归属**: 
- 无所有权转移

**注意事项**:
1. 启用或禁用参数变化日志
2. 静态方法，全局生效
3. 线程安全

**使用例程**:
```cpp
// 启用日志
ParamLogger::setEnabled(true);

// 禁用日志
ParamLogger::setEnabled(false);
```

---

### logChanges() - 记录参数变化

```cpp
static void logChanges(const std::string& name);
```

**参数说明**:
- `name` (输入): 参数名称

**返回值**: 无

**所有权归属**: 
- 无所有权转移

**注意事项**:
1. 记录参数变化
2. 只有在启用日志时才输出
3. 输出到 std::cout
4. 线程安全

**使用例程**:
```cpp
// 启用日志
ParamLogger::setEnabled(true);

// 记录参数变化
ParamLogger::logChanges("Exposure");
// 输出: Param changed: Exposure

// 禁用日志后不再输出
ParamLogger::setEnabled(false);
ParamLogger::logChanges("Gain");
// 没有输出
```

---

## 私有成员

### enabled_ - 日志启用状态

```cpp
static bool enabled_;
```

**说明**: 静态成员变量，表示是否启用日志

---

## 典型使用场景

### 场景 1: 基本使用

```cpp
// 启用日志
ParamLogger::setEnabled(true);

// 记录参数变化
ParamLogger::logChanges("Brightness");
ParamLogger::logChanges("Contrast");
```

### 场景 2: 条件启用

```cpp
// 在调试模式下启用日志
#ifdef DEBUG
ParamLogger::setEnabled(true);
#else
ParamLogger::setEnabled(false);
#endif

// 记录参数变化
ParamLogger::logChanges("Exposure");
```

### 场景 3: 临时禁用

```cpp
// 默认启用
ParamLogger::setEnabled(true);

// 临时禁用
ParamLogger::setEnabled(false);

// 执行一些操作
perform_operations();

// 重新启用
ParamLogger::setEnabled(true);
```

### 场景 4: 在参数处理器中使用

```cpp
class ParamProcessor {
public:
    void onParamChanged(const std::string& name) {
        // 记录参数变化
        ParamLogger::logChanges(name);
        
        // 处理参数变化
        processParam(name);
    }
};
```

### 场景 5: 批量操作

```cpp
// 禁用日志以提高性能
ParamLogger::setEnabled(false);

// 批量设置参数
for (int i = 0; i < 100; ++i) {
    setParam("param_" + std::to_string(i), i);
}

// 重新启用日志
ParamLogger::setEnabled(true);
```

---

## 注意事项

1. **静态方法**: 所有方法都是静态方法
2. **全局生效**: setEnabled() 影响所有调用
3. **输出目标**: 日志输出到 std::cout
4. **线程安全**: 使用静态变量，需要注意线程安全
5. **性能**: 启用日志会影响性能
6. **简单功能**: 只提供简单的日志记录功能

---

## 相关文档

- [ParamControl](V4L2Param_ParamControl) - 参数控制
- [ParamProcessor](V4L2Param_ParamProcessor) - 参数处理器
- [V4L2 参数模块总览](V4L2Param_README)