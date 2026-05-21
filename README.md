# 利用 Renode 调试 AM 程序

![demo](./demo.png)

## 问题来源

通过在 npc/nemu 的仿真中接入 gdbstub 来支持 gdb 调试，如果需要支持完整的 gdb 调试功能
需要实现很多繁杂的功能，且性能较差。而且容易写出很多额外的 bug（比如我自己接的 gdbstub
在打断点时经常莫名其妙的触发 gdb 的异常，且栈帧信息经常不正确）。

与其再花大量时间和精力来完善 gdbstub 的功能，不如直接使用一个成熟正确模拟器来进行调试，
同时可以避免因为npc/nemu的自身bug导致的非 AM 软件问题的干扰。


## 解决方案

Renode 是一个开源的模拟器，主要用于嵌入式系统的开发和调试，支持自定义的 SoC 模型和外设。

> Renode addresses this issue by letting you run unmodified binaries identical to the ones
> you would normally flash onto their target hardware on a virtual board or system of boards.
> Renode 通过允许您在虚拟板或板级系统上运行与通常刷写到目标硬件上的二进制文件完全相同的未修改
> 二进制文件来解决此问题。

> One important aspect of the tool is that it simulates not only CPUs but entire SoCs 
> (e.g., heterogeneous multicore SoCs and various peripherals) as well as the wired or wireless
> connections between them, allowing users to address complex scenarios and test real production
> software.
> 该工具的一个重要方面是，它不仅可以模拟 CPU，还可以模拟整个 SoC（例如，异构多核 SoC 和各种外围设备），
> 以及它们之间的有线或无线连接，使用户能够解决复杂的场景并测试真实的生产软件。

Renode 支持通过嵌入 python 脚本来定义 SoC 模型和外设，并且提供了 gdb 远程调试功能，
~~实际性能远超我自己的实现~~

安装 Renode： <https://github.com/renode/renode>

# 使用方法

## 启动 Renode GDB Server

使用 `server` 模式并显式传入 ELF 文件：

```sh
ARCH=riscv32e-ysyxsoc ./run-gdb.sh server path/to/program.elf
ARCH=riscv32e-npc ./run-gdb.sh server ./dut/rtthread-riscv32e-npc.elf
```

脚本会根据 `ARCH` 选择对应的 `$ARCH.resc`，并使用匹配的内存布局启动 Renode。

- `riscv32e-ysyxsoc`：复位 PC 为 `0x30000000`，原始镜像加载到 flash `0x30000000`
- `riscv32e-npc`：复位 PC 为 `0x80000000`，原始镜像加载到 PMEM `0x80000000`
- `riscv32-nemu`：复位 PC 为 `0x80000000`，原始镜像加载到 PMEM `0x80000000`
- UART 地址：`0x10000000` （NEMU 为 `0xa00003f8`）
- CLINT timer 读取地址：`0x02000048` 和 `0x0200004c`
- GDB server 默认端口：`3333`

`run-gdb.sh` 期望 ELF 旁边存在一个同名的原始镜像，后缀为 `.bin`。Renode 会通过
`LoadBinary` 加载该镜像，而不是使用较慢的 ELF loader；原始 ELF 仍然提供给 GDB 用于符号
调试。

如需修改 GDB server 端口，可以设置 `GDB_PORT=<port>`。如果使用非默认端口，需要同步修改
`start.gdb` 中的连接端口。

## 连接 GDB

使用匹配的 wrapper 启动 GDB：

```sh
ARCH=riscv32e-npc ./run-gdb.sh gdb ./dut/rtthread-riscv32e-npc.elf
```

`run-gdb.sh` 会从 `start.gdb` 读取启动命令，默认连接到 `:3333`。如果启动 server 时修改了
`GDB_PORT`，连接前也需要将 `start.gdb` 改为相同端口。

## CPU Fault 后重新开始调试

如果 CPU fault 导致 GDB 断开链接，保持 Renode monitor 打开，并执行：

```renode
runMacro $restart_gdb
```

然后使用最初的命令重新连接 GDB。该 macro 会暂停机器、停止已有 GDB server、复位 CPU、
将 `cpu PC` 设置为 `0x30000000`，并在配置的 `GDB_PORT` 上重新启动 GDB server。

这个快速重启流程不会重新加载 ELF。适用于 flash 中程序镜像仍然完整，并且运行时可以在启动
时重新初始化 RAM 的情况。

如果还需要从 flash 镜像恢复内存内容，使用完整重启：

```renode
runMacro $reload_gdb
```

然后在 gdb 中执行 `reconnect` 该命令由 .gdb 文件定义，会断开当前连接并重新连接到 GDB server。

# 添加到 AM 的 Makefile Target

```Makefile
ifneq ($(filter gdb-server,$(MAKECMDGOALS)),)

# 加入 -O0
CFLAGS += -O0 -g
CXXFLAGS += -O0 -g

else

CFLAGS += -O3
CXXFLAGS += -O3

endif

gdb-server: insert-arg
	@echo "CFLAGS: $(CFLAGS)"
	@cd $(YSYX_HOME)/renode && ./run-gdb.sh server $(IMAGE).elf

gdb-client:
	@cd $(YSYX_HOME)/renode && ./run-gdb.sh gdb $(IMAGE).elf
```


其中 `$(YSYX_HOME)/renode` 是放置本项目的路径，该部分内容放置在 am/Makefile 中使用 CFLAGS 和 CXXFLAGS 之前，以确保在 gdb-server 目标中使用 -O0 和 -g，而在其他目标中使用优化。

之后可以通过
```sh
make ARCH=riscv32e-npc gdb-server
make ARCH=riscv32e-npc gdb-client
```
等命令来启动 Renode 的 GDB server 和 client 进行调试。
