# 实验十 Shell

> **仓库说明**：原课程实验十（Shell）已与实验九（操作系统安全）合并至 [HNU_OS_lab9](https://github.com/Coco-mu/HNU_OS_lab9)。本仓库同步保留 Shell 部分全部源码、作业记录、操作说明与截图（**不含实验报告文档**），方便单独构建运行。

> **状态：已按官网指导书重构报告（保留官网原章节标题“lab9 作业”并注明笔误），完成本地 QEMU 交互实测并归档全部截图（`图01.png`～`图13.png`）。**

## 一、实验目的

将 PL011 串口接收中断（IRQ 33）、272 字节环形缓冲区、`sem_uart_rx` 信号量、Shell 任务（优先级 9）与系统 Tick 组合为可交互最小 Shell，并验证实用指令 `top` 与 `tick`。

## 二、目录结构

```text
HNU_OS_lab10/
|-- README.md
|-- 验收终端操作.md
|-- 官方网页原文.rst
|-- src/
|   |-- CMakeLists.txt
|   |-- aarch64-qemu.ld
|   |-- main.c
|   |-- bsp/（含 print.c、prt_exc.c、hwi_init.c、timer.c、start.S 等）
|   |-- include/（含 prt_shell.h、prt_sem.h、prt_task.h、prt_tick.h 等）
|   |-- kernel/（sem/、task/prt_task.c、sched/、tick/prt_tick.c）
|   `-- shell/（CMakeLists.txt、shmsg.c）
|-- 作业/有用指令.md
`-- 实验截图/（图01.png～图13.png，与正文图号一一对应）
```

## 三、怎么跑

1. 执行 `export PATH="/opt/homebrew/opt/lld/bin:$PATH"`、`cmake -S src -B build`、`cmake --build build` 构建 `build/miniEuler`。
2. 启动 QEMU 等待 `miniEuler #` 提示符。
3. 依次输入 `top` 回车、`tick` 回车，观察任务表与实时 Tick 输出。
4. 按 `Ctrl-A` 松开后按 `X` 正常退出 QEMU。

## 四、关键结论

| 内容 | 结论 |
|---|---|
| 接收与缓冲 | `OsUartRxHandle` 将字符写入 272 字节环形缓冲 `shellBuf` 并 `PRT_SemPost(sem_uart_rx)` |
| 解析与回显 | `ShellTask` 在 `PRT_SemPend` 唤醒后读缓冲、回显，遇到 `\r`（CR）分发命令 |
| `top`（作业核心指认） | `OsDisplayTasksInfo` 遍历 `g_runQueue`，实测输出 PID 1（优先级 63，栈 4096）、PID 0（优先级 9，栈 4096），`Total 2 tasks` |
| `tick`（配套验证） | `OsDisplayCurTick` 读取 `g_uniTicks`，本次实测输出 `Current Tick: 2576`（随运行时间递增） |
| 已知局限 | 前缀比较过宽、`cmd[idx++]` 缺上界保护，且自动化脚本输入须用 `\r` 而非 `\n` |

## 五、材料对应关系

| 文件 | 对应内容 |
|---|---|
| `src/include/prt_shell.h`、`src/bsp/print.c`、`prt_exc.c` | 控制块定义与串口接收中断通路 |
| `src/shell/shmsg.c`、`src/shell/CMakeLists.txt` | Shell 任务主循环与构建接入 |
| `src/kernel/task/prt_task.c`、`src/kernel/tick/prt_tick.c` | `top` 与 `tick` 显示函数实现 |
| `作业/有用指令.md` | 作业说明记录 |
| `实验截图/图01.png`～`图13.png` | 工具版本、代码、通路示意图与 QEMU 交互实测截图 |

GitHub 仓库：<https://github.com/Coco-mu/HNU_OS_lab10>
