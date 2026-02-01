# Sys 系统监控模块 API 文档

## 概述

Sys 模块提供系统监控功能，包括 CPU 使用率、内存使用率等系统资源监控。

## 模块组成

### 核心类

| 类 | 文档 | 说明 |
|----|------|------|
| `CpuMonitor` | [cpumonitor_wiki.md](./cpumonitor_wiki.md) | CPU 监控 |
| `MemoryMonitor` | [memorymonitor_wiki.md](./memorymonitor_wiki.md) | 内存监控（未完成） |
| `Base` | [base_wiki.md](./base_wiki.md) | 基础工具函数（未完成） |

## 功能特性

### CPU 监控

- CPU 使用率查询
- CPU 核心级别监控
- 负载平均值查询
- 实时监控

### 内存监控

- 内存使用率查询
- 可用内存查询
- 缓存和缓冲区查询

### 基础工具

- 文件操作
- 字符串处理
- 时间处理

## 使用示例

### CPU 监控

```cpp
// 获取总 CPU 使用率
auto info = CpuMonitor::instance().getCpuInfo();
printf("CPU Usage: %.2f%%\n", info.total);

// 获取所有 CPU 核心
auto infos = CpuMonitor::instance().getAllCpuInfo();
for (const auto& info : infos) {
    printf("CPU %d: %.2f%%\n", info.cpu_id, info.total);
}

// 获取负载平均值
auto load = CpuMonitor::instance().getLoadAvg();
printf("Load: %.2f, %.2f, %.2f\n", load[0], load[1], load[2]);
```

### 内存监控

```cpp
// 获取内存信息
auto mem_info = MemoryMonitor::instance().getMemoryInfo();
printf("Memory Usage: %.2f%%\n", mem_info.usage);
printf("Available: %.2f GB\n", mem_info.available / 1024.0 / 1024.0 / 1024.0);
```

## 线程安全

- CpuMonitor: 线程安全，所有操作都是线程安全的
- MemoryMonitor: 线程安全，所有操作都是线程安全的

## 性能优化

- 使用状态缓存减少文件读取
- 批量查询减少开销
- 合理设置监控间隔

## 错误处理

- 检查文件访问权限
- 处理文件格式错误
- 记录错误日志

## 相关模块

- [Utils 模块](.Utils_READMEREADME.md) - 通用工具

## 参考资料

- [Linux /proc 文件系统](https://www.kernel.org/doc/html/latest/filesystems/proc.html)
- [CPU Usage](https://en.wikipedia.org/wiki/CPU_time)
- [Memory Management](https://www.kernel.org/doc/html/latest/mm/)

## 注意事项

1. **文件访问**: 依赖 /proc 文件系统
2. **权限**: 需要读取 /proc 文件的权限
3. **性能**: 频繁查询可能影响性能
4. **线程安全**: 所有操作都是线程安全的
5. **单位**: 注意单位转换（字节→KB→MB→GB）

## 版本历史

- v1.0 - 初始版本，支持基本系统监控