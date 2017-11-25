第一个commit主要3个文件
- kernel/linker.ld
- kernel/src/arch/i686/start.S
- kernel/src/kernel.cpp


kernel/linker.ld

```
// bootloader将查找镜像并在ENTRY指定入口开始
ENTRY(_start);

// 告诉链接器内核的各个部分最终放入镜像的位置
SECTIONS {
        // 开始位置
	. = 0x100000;

        // 首先需要multiboot header，因为bootloader需要靠它识别
        // 接下来才是.text section
	.text : {
		*(multiboot)
		*(.text)
	}

        // Read-only 数据
	.rodata ALIGN(4096) : {
		*(.rodata)
	}

        // Read-write 数据
	.data ALIGN(4096) : {
		*(.data)
	}

        // Read-write 数据
	.bss ALIGN(4096) : {
		*(.bss)
	}
}
```

kernel/src/arch/i686/start.S
```
// 首先，我们使用的bootloader是GRUB，所以需要让GRUB获取一些基本信息才能引导
// 我们给GRUB的信息使用标准的 'Multiboot'
// 定义一个有效的可以被GRUB识别的'Multiboot header',需要一些硬编码
.section multiboot
.align 4
// 0x1BADB002是MAGIC，GRUB通过它获取我们内核的位置
.long 0x1BADB002
// 0x3即(1 << 0) | (1 << 1)，它告诉GRUB加载模块在页边界和memory map
.long 0x3
// 最后计算包含前面所有内容的校验和
.long -(0x1BADB002 + 0x3)

// linker脚本指定_start为入口指针，bootloader将跳转到这
.section .text
.global _start
.type _start, @function
_start:
        // 到这里，bootloader已经加载内核到32位保护模式在x86的
        // 机器上。中断被关闭，内存页不可用，内核对CPU有完全控制
        // 权。

        // 设置栈，设置esp寄存器指向内核栈顶
	mov $kernel_stack, %esp

	push $0
	push $0
	mov %esp, %ebp

	push %ebx
	push %eax

        // 调用C++语言内核
	call kernel_main

// 如果系统出现奇奇怪怪的问题，由内核的C代码return，将电脑进入死循环
_halt:
        // 关闭中断
	cli
        // 停止CPU
	hlt
        // 如果没有停止，再试一次
	jmp _halt
// 设置_start为当前地址'.'，减去开始地址，是为了debugging或者调用跟踪
.size _start, . - _start

// 这个section包含的数据将被初始化为0，当内核被加载
.section .bss
// C语言运行需要栈，这里我们申请4096 bytes
.align 4096
.skip 4096

kernel_stack:
```

kernel/src/kernel.cpp

```
#include <stddef.h>
#include <stdint.h>

extern "C" void kernel_main(uint32_t, uintptr_t)
{
        // x86中VGA文本模式内存起始地址
		uint8_t* video = (uint8_t*) 0xB8000;
        // VGA缓冲区二进制位如QBBBPFFFCCCCCCCC, 其中:
        // - Q 背景色亮度位
        // - B 背景色位
        // - P 前景色亮度位
        // - F 前景色位
        // - C ASCII字符位
		const char* hello = "Hello Wrold! Form INLOW";
		for (size_t i = 0; i < 23; i++)
		{
				video[2 * i] = hello[i];
                                // 0x07为亮灰色前景色黑背景
				video[2 * i + 1] = 0x07;
		}
}
```