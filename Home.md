# uCore-Tutorial-Code-2022A说明
## 项目文档
> 地址：https://jude-lu.github.io/uCore-Tutorial-Code-2022A/
### 如何部署
### 添加注释
## 使用说明

### 总体概述
#### 约定
每个模块中都必须包含4个文件：`defs.h`、`log.h`、`dependency.h`、`module.h`
1. `defs.h`规定了uCore项目的所有语义规范，如需开发其它模块，也要遵守该约定，包含类型定义、宏定义和riscv汇编函数
2. `log.h`规定了uCore项目的打印输出规范，如需在其它模块中输出内核调试信息，也要引用该文件，包含了不同级别的调试输出函数
3. `dependency.h`列出了该模块需要内核提供的所有函数，如需使用该模块，必须要在内核中有相应的实现，否则无法运行，没有列出的函数默认模块自己可以提供支持
4. `module.h`列出了该模块可以向内核提供的全部功能，内核如需使用该模块，只需引用该头文件即可，模块中所有对外暴露的接口函数和数据结构都应在该头文件中被包含
#### 理念

总体设计思路是：使OS的各个功能模块完全解耦，互相之间没有依赖。有些模块的函数可能确实需要另一个模块的函数接口，但是我们在设计时不直接调用其接口，而是需要使用者提供一个提供该功能的函数地址，传入对应的结构体中。

由于目前uCore的所有模块均为同一团队设计，所以这里无需对齐，可以直接将另一个模块的函数地址直接传入。但如果之后某一模块的函数接口发生了修改，则与其关联的模块均无需修改，而由该模块的使用者来完成二者的对齐工作，将新函数的地址传入。

有两处例外：一是utils模块，该模块不属于功能模块，而是工具类，故其它模块可以直接调用该模块的函数接口；二是console模块，该模块属于功能模块，但是每个模块都需要其提供的打印功能来debug（当然也可以都删除，就实现了完全解决依赖，但这样显然不好），全部按照一般的设计显得很啰嗦，故采用了extern的方法绕开这个问题，向使用者示意，这里需要一个统一的打印输出函数，对于uCore而言，就是console模块。

#### 结构

为了说明模块之间确实已经完全解耦，我们将整个项目完全包含在一个没有分支的目录下，一共有三类文件夹：一是模块的文件夹，二是每章OS的文件夹，三是辅助的文件（如bootloader、nfs、asm、script等）。每个模块的文件夹下都有单独的Makefile，可以编译成静态库文件。每个OS文件夹都可以编译成内核kernel，如需使用任何模块直接链接对应的静态库即可。理论上，可以实现模块与OS在不同的项目中，但是这样需要将使用到的模块的所有头文件都拷贝一份到OS文件夹中，不是很有必要，所以暂且放在同一根目录下，可以直接通过modules.h进行引用，具体设计可参见代码。

### 模块划分

#### console

- 描述：包含3个源文件`console.c`、`printf.c`、`sbi.c`，主要负责最底层输入输出等操作。

- 函数：

  ```c
  void consputc(int);
  int consgetc();
  void console_init();
  
  void printf(char*, ...);
  
  void console_putchar(int);
  int console_getchar();
  void shutdown();
  void set_timer(uint64);
  ```
- 评价：该模块中的函数实现均为直接调用汇编ecall完成底层任务，其它模块基本都需要其提供的printf和shutdown函数，采用全局定义，其实现即在该模块中。（与其它模块的设计不太一样）
  
- dependency:

    ```c
    extern int procid();
    extern int threadid();
    ```
- module:

    ```c
    #include "console.h"
    #include "printf.h"
    #include "sbi.h"
    ```
#### disk
dependency:
```c
#include "string.h"

extern int PID;

extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
```
module:
```c
#include "bio.h"
#include "virtio.h"
```
#### easy-fs
dependency:
```c
#include "string.h"

extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
```
module:
```c
#include "fs.h"
#include "file.h"
```
#### kernel-vm

- 描述：包含三个源文件`kalloc.c`、`map.c`、`vm.c`，负责全部存储部分的管理。

- 函数：

    ```c
    void* kalloc();
    void kfree(void*);
    void kinit();
    
    void kvmmap(pagetable_t, uint64, uint64, uint64, int);
    int mappages(pagetable_t, uint64, uint64, uint64, int);
    int uvmmap(pagetable_t, uint64, uint64, int);
    void uvmunmap(pagetable_t, uint64, uint64, int);
    pagetable_t uvmcreate();
    void uvmfree(pagetable_t, uint64);
    int uvmcopy(pagetable_t, pagetable_t, uint64);
    
    pte_t* walk(pagetable_t, uint64, int);
    uint64 walkaddr(pagetable_t, uint64);
    uint64 useraddr(pagetable_t, uint64);
    void freewalk(pagetable_t);
    int copyout(pagetable_t, uint64, char*, uint64);
    int copyin(pagetable_t, char*, uint64, uint64);
    int copyinstr(pagetable_t, char*, uint64, uint64);
    int either_copyout(pagetable_t, int, uint64, char*, uint64);
    int either_copyin(pagetable_t, int, uint64, char*, uint64);
    ```

- 评价：`kalloc.c`主要负责物理内存的管理，`vm.c`主要负责虚拟内存的管理，`map.c`主要负责页表的管理。有一点说明：三个文件中的函数或许不够凝练（如copy函数等），不能完全把kernel-vm模块最有共性的内容抽取出来，是因为ucore项目的历史原因，如果过于追求common，则每章的os都要实现完全相同的很多函数，使代码的冗余度增加。后期可以考虑更细粒度的模块划分，将非最核心的函数拿出到二级模块中，作为ucore项目的特殊适配模块。
  
- dependency:
  
    ```c
    #include "string.h"
    
    extern char ekernel[];
    extern char trampoline[];
    
    extern void printf(char*, ...);
    extern int procid();
    extern int threadid();
    extern void dummy(int, ...);
    extern void shutdown();
    ```
    
- module:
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
#### sync
dependency:
```c
#include "queue.h"

extern void printf(char*, ...);
extern int procid();
extern int threadid();
extern void dummy(int, ...);
extern void shutdown();
```
module:
```c
#include "sync.h"
```
#### syscall

- 描述：只有一个源文件`syscall.c`，主要负责系统调用的处理。

- 结构体：

  ```c
  struct syscall_context{
      // ch2 syscall
      uint64 (*sys_write)(int fd, uint64 va, uint64 len);
      void (*sys_exit)(int code);
      // 省略其它章节的系统调用函数指针定义
      // ……
  };
  ```
  
- 函数

  ```c
  int syscall(uint64 a0, uint64 a1, uint64 a2, uint64 a3, uint64 a4, uint64 a5, uint64 a6, uint64 a7);
  void set_syscall(struct syscall_context *sys_context);
  ```

- 评价：syscall模块只需要完成一个功能，根据传入的syscall id调用对应的syscall函数，起到一个分发的作用。至于具体的syscall实现虽然每章有共同之处，但放在每章分别实现，只需在初始化时传入函数指针即可。

- dependency:
    ```c
    extern void printf(char*, ...);
    extern int procid();
    extern int threadid();
    extern void dummy(int, ...);
    extern void shutdown();
    ```
    
- module:
    ```c
    #include "syscall_ids.h"
    #include "syscall.h"
    ```
#### task-manage
- 描述：只有一个源文件`processor.c`，主要负责任务的调度。

- 结构体：

  ```c
  struct manager {
      void* (*create)();
      void (*remove)(void* p);
      void* (*get_task_by_id)(int id);
      int (*get_id_by_task)(void* p);
      void (*add)(void* p);
      void* (*fetch)();
  };
  ```
  
- 函数

  ```c
  void set_manager(struct manager*);
  void* curr_task();
  void set_curr(void*);
  void* get_task(int);
  int get_id(void*);
  void* alloc_task();
  void free_task(void*);
  void add_task(void*);
  void* fetch_task();
  ```
  
- 评价：任务调度模块实际上只定义了接口，但没有做任何的实现，manager结构体的所有函数实现放在每章分别实现：ch3-ch4采用循环遍历，ch5-ch8采用队列先进先出。当需要该模块提供函数功能时，manager中的函数不对外暴露，而使用头文件中定义的函数。对于ch3-ch7，”任务“即指的是进程，但对于ch8，这里采用了一种取巧的设计：创建与结束的单位是进程，而调度和阻塞的单位是线程，具体原因可以阅读代码理解，之后或许可以采用更有的方法改进这里的语义约定。

- dependency:
    ```c
    extern void printf(char*, ...);
    extern int procid();
    extern int threadid();
    extern void dummy(int, ...);
    extern void shutdown();
    ```
- module:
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

- 描述：完成了两个工具类`string.c`、`queue.c`的简单实现。

- 结构体：

  ```c
  struct queue {
      int *data;
      int size;
      int front;
      int tail;
      int empty;
  };
  ```
  
- 函数

  ```c
  void init_queue(struct queue *, int, int *);
  void push_queue(struct queue *, int);
  int pop_queue(struct queue *);
  int is_empty(struct queue *);
  
  int memcmp(const void *, const void *, uint);
  void *memmove(void *, const void *, uint);
  void *memset(void *, int, uint);
  char *safestrcpy(char *, const char *, int);
  int strlen(const char *);
  int strncmp(const char *, const char *, uint);
  char *strncpy(char *, const char *, int);
  ```

- 评价：因为C语言此处没有像Rust一样的基本工具类，沿用原来uCore的设计手动实现了两个比较重要的工具类，在其它模块中调用，只需引入相应的头文件，链接相应的静态库即可。严格地说不属于uCore必需的模块，设计者可以给出自己的实现。

- dependency:

    ```c
    extern void printf(char*, ...);
    extern int procid();
    extern int threadid();
    extern void dummy(int, ...);
    extern void shutdown();
    ```
- module:

    ```c
    #include "string.h"
    #include "queue.h"
    ```
### 模块关系
![](https://jude-lu.github.io/uCore-Tutorial-Code-2022A/dir_b545e7c90c84f0fd9866e0dc03b9bbc1_dep.png)

## 如何运行