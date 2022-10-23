# uCore-Tutorial-Code-2022A说明
## 项目文档
> 地址：https://jude-lu.github.io/uCore-Tutorial-Code-2022A/
### 如何部署
### 添加注释
## 使用说明
每个模块中都必须包含4个文件：`defs.h`、`log.h`、`dependency.h`、`module.h`
1. `defs.h`规定了uCore项目的所有语义规范，如需开发其它模块，也要遵守该约定，包含类型定义、宏定义和riscv汇编函数
2. `log.h`规定了uCore项目的打印输出规范，如需在其它模块中输出内核调试信息，也要引用该文件，包含了不同级别的调试输出函数
3. `dependency.h`列出了该模块需要内核提供的所有函数，如需使用该模块，必须要在内核中有相应的实现，否则无法运行，没有列出的函数默认模块自己可以提供支持
4. `module.h`列出了该模块可以向内核提供的全部功能，内核如需使用该模块，只需引用该头文件即可，模块中所有对外暴露的接口函数和数据结构都应在该头文件中被包含
### 模块划分
#### console
dependency:
```c
extern int procid();
extern int threadid();
```
module:
```c
#include "console.h"
#include "printf.h"
#include "sbi.h"
```
#### disk
dependency:
```c
extern int PID;

extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
extern void *memset(void *, int, uint);
```
module:
```c
#include "bio.h"
#include "virtio.h"
```
#### easy-fs
dependency:
```c
extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
extern void *memmove(void *, const void *, uint);
extern void *memset(void *, int, uint);
extern int strncmp(const char *, const char *, uint);
extern char *strncpy(char *, const char *, int);
```
module:
```c
#include "fs.h"
#include "file.h"
```
#### kernel-vm
dependency:
```c
extern char ekernel[];
extern char trampoline[];

extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
extern void *memmove(void *, const void *, uint);
extern void *memset(void *, int, uint);
```
module:
```c
#include "kalloc.h"
#include "vm.h"
#include "map.h"
```
#### pipe
dependency:
```c
extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
```
module:
```c
#include "pipe.h"
```
#### syscall
dependency:
```c
extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
```
module:
```c
#include "syscall_ids.h"
#include "syscall.h"
```
#### task-manage
dependency:
```c
extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
```
module:
```c
#include "processor.h"
```
#### trap
dependency:
```c
extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
extern void set_timer(uint64);
```
module:
```c
#include "trap.h"
#include "plic.h"
#include "timer.h"
```
#### utils
dependency:
```c
extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
```
module:
```c
#include "string.h"
#include "queue.h"
```
### 模块关系
## 如何运行