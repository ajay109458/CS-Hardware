# 12 — Embedded Systems

> From register-level GPIO to RTOS tasks, bootloaders, and linker scripts.

---

## Table of Contents

1. [Embedded vs General Purpose](#1-embedded-vs-general-purpose)
2. [Microcontroller Anatomy](#2-microcontroller-anatomy)
3. [ARM Cortex-M Deep Dive](#3-arm-cortex-m-deep-dive)
4. [Memory Map](#4-memory-map)
5. [Startup Sequence](#5-startup-sequence)
6. [Peripheral Programming: GPIO, UART, SPI, I2C](#6-peripheral-programming-gpio-uart-spi-i2c)
7. [Interrupts and NVIC](#7-interrupts-and-nvic)
8. [DMA](#8-dma)
9. [RTOS Concepts and FreeRTOS](#9-rtos-concepts-and-freertos)
10. [Power Management](#10-power-management)
11. [Bootloader Design](#11-bootloader-design)
12. [Linker Scripts](#12-linker-scripts)
13. [Exercises](#13-exercises)
14. [Key Takeaways](#14-key-takeaways)

---

## 1. Embedded vs General Purpose

### Fundamental Constraints

Embedded systems are computers designed for a **specific function** within a larger system. They are constrained in ways a desktop PC is not:

| Constraint | Embedded | General Purpose |
|------------|----------|-----------------|
| Power | µA to mA sleep; battery for years | Watts to hundreds of watts |
| Memory | KB to MB of RAM | GB to TB |
| Cost | Cents to dollars per unit | Hundreds to thousands |
| Area | Single chip, often < 5mm² | Multi-chip platform |
| Real-time | Hard deadlines (missing = failure) | Soft or none |
| OS | Bare-metal or RTOS | Full OS (Linux, Windows) |
| Updates | Often impossible in field | Routine |

### Bare-Metal vs RTOS vs Embedded Linux

```
Abstraction
    ^
    |  Embedded Linux    (kernel, drivers, glibc, Python possible)
    |                    Cortex-A series, > 64 MB RAM, MMU required
    |
    |  RTOS              (FreeRTOS, Zephyr, ThreadX, VxWorks)
    |                    Tasks, queues, semaphores, no MMU required
    |                    Cortex-M3/M4/M7, 32 KB – 2 MB RAM
    |
    |  Bare-Metal        (no OS; superloop or interrupt-driven)
    |                    Cortex-M0/M0+, 2 KB – 32 KB RAM
    |
    +------------------------------------------------> Complexity / Resources
```

**Bare-metal superloop**:
```c
int main(void) {
    hw_init();
    while (1) {
        read_sensors();
        run_control_law();
        update_outputs();
        // No preemption, no scheduler — just loop forever
    }
}
```

**Hard real-time**: A deadline that, if missed, causes system failure. Airbag deployment, anti-lock brakes, cardiac pacemaker — missing a deadline by 1 ms can be fatal.  
**Soft real-time**: Degraded quality if deadline missed but not catastrophic. Video playback, audio streaming.

---

## 2. Microcontroller Anatomy

A microcontroller (MCU) integrates CPU, memory, and peripherals on a **single chip**. Nothing is off-chip except power and I/O pins.

```
+-------------------------------------------------------+
|                    MCU Die                            |
|                                                       |
|  +----------------+   +--------+   +--------+        |
|  |  CPU Core      |   | Flash  |   | SRAM   |        |
|  | (ARM Cortex-M) |   | 256 KB |   | 64 KB  |        |
|  +-------+--------+   +--------+   +--------+        |
|          |                                            |
|  +-------+--------------------------------------+     |
|  |              AHB/APB Bus Matrix               |     |
|  +--+--------+--------+--------+--------+-------+     |
|     |        |        |        |        |             |
|  +--+--+  +--+--+  +--+--+  +--+--+  +-+---+        |
|  |GPIO |  |UART |  | SPI |  | I2C |  | ADC |        |
|  +-----+  +-----+  +-----+  +-----+  +-----+        |
|                                                       |
|  +----------+  +-------+  +---------+  +--------+    |
|  | Timers   |  |  DMA  |  |   USB   |  |  CAN   |    |
|  +----------+  +-------+  +---------+  +--------+    |
|                                                       |
|  +--------------------------------------------------+ |
|  |  Power Management Unit (PMU) / Clock Tree (RCC)  | |
|  +--------------------------------------------------+ |
+-------------------------------------------------------+
```

### ARM Cortex-M Family

| Core | Architecture | Features | Typical Use |
|------|-------------|----------|-------------|
| M0 | ARMv6-M | Thumb only, no HW div | Ultra-low-cost, IoT sensors |
| M0+ | ARMv6-M | Same + single-cycle GPIO | Low power, < 1 µA sleep |
| M3 | ARMv7-M | Thumb-2, HW div, no FPU | Mid-range MCUs (STM32F1) |
| M4 | ARMv7E-M | M3 + DSP + optional FPU | Motor control, audio (STM32F4) |
| M7 | ARMv7E-M | M4 + double FPU, cache | High performance (STM32H7) |
| M33 | ARMv8-M | TrustZone security | Secure IoT (STM32L5) |

---

## 3. ARM Cortex-M Deep Dive

### Thumb-2 ISA

Cortex-M uses the **Thumb-2** instruction set: a mix of 16-bit and 32-bit instructions. This gives code density close to 8-bit MCUs with performance close to 32-bit ARM.

```asm
// 16-bit Thumb instructions (most common ops)
MOVS  R0, #5        ; R0 = 5         (16-bit)
ADDS  R1, R0, R2   ; R1 = R0 + R2   (16-bit)
BX    LR            ; return         (16-bit)

// 32-bit Thumb-2 for wider immediates or special ops
MOVW  R0, #0x1234  ; 32-bit move wide (32-bit instruction)
MRS   R0, CONTROL  ; read special register (32-bit)
```

There is no mode switch between ARM and Thumb — the CPU is always in Thumb state on Cortex-M. The LSB of a function pointer is always 1 (indicates Thumb mode) but the actual branch target has it cleared.

### NVIC — Nested Vectored Interrupt Controller

The NVIC is integrated into the Cortex-M core (not a separate chip like the 8259 PIC).

```
+--------+     IRQ line      +--------+     exception     +--------+
|Peripheral|  ------------->  | NVIC   |  ------------->  |  CPU   |
+--------+                   |Priority|                   +--------+
                             |Pending |
                             |Active  |
                             +--------+
```

Key features:
- **Priority levels**: 8 to 256 levels depending on implementation (STM32 uses 16 levels = 4 bits)
- **Nesting**: Higher-priority interrupt can preempt a lower-priority ISR
- **Tail chaining**: Back-to-back ISRs skip the full push/pop of exception entry/exit — only 6 cycles between ISRs
- **Late arrival**: If a higher-priority IRQ arrives during exception entry stacking, it preempts without repeating the stack push

**Interrupt priority registers**:
```c
// STM32: configure UART1 interrupt priority
NVIC_SetPriority(USART1_IRQn, 5);  // lower number = higher priority
NVIC_EnableIRQ(USART1_IRQn);
```

**Priority grouping** (AIRCR register): splits priority bits into group priority (preemption) and sub-priority (tie-breaking within same group priority).

### SysTick

A 24-bit downcounter that generates an interrupt when it reaches zero. Used as the RTOS tick timer.

```c
// Configure SysTick for 1 ms tick at 72 MHz
SysTick->LOAD = 72000 - 1;    // reload value: ticks per ms
SysTick->VAL  = 0;             // clear current value
SysTick->CTRL = SysTick_CTRL_CLKSOURCE_Msk  // use core clock
              | SysTick_CTRL_TICKINT_Msk     // enable interrupt
              | SysTick_CTRL_ENABLE_Msk;     // start
```

### MPU — Memory Protection Unit

Available on M3/M4/M7 (optional on M0+). Defines up to 8 memory regions with access permissions:

```
Region 0: Flash    0x08000000 - 0x0807FFFF  RO, Exec allowed
Region 1: SRAM     0x20000000 - 0x2000FFFF  RW, No exec
Region 2: Periph   0x40000000 - 0x5FFFFFFF  RW, Strongly ordered
Region 3: Stack    0x2000E000 - 0x2000FFFF  RW, No exec, privileged only
```

Used with RTOS: each task gets its own MPU configuration — stack overflow or wild pointer causes a fault instead of silent corruption.

### FPU on M4/M7

The Cortex-M4 FPU (FPv4-SP) supports single-precision floating-point. M7 (FPv5-DP) adds double-precision.

```c
// Enable FPU (must be done before any FP instruction!)
SCB->CPACR |= (0xF << 20);  // CP10 and CP11 full access
__ISB();  // instruction sync barrier
__DSB();  // data sync barrier
```

The FPU adds 32 extra registers (S0-S31, or D0-D15 as doubles). The NVIC automatically saves/restores them on interrupt if the FPU was used (lazy stacking — only saved if FP context is actually needed, saving ~12 cycles).

---

## 4. Memory Map

The ARM Cortex-M uses a **fixed** 4 GB address space divided into well-defined regions:

```
0xFFFFFFFF +---------------------------+
           |   Vendor-specific         |
           |   (ROM tables, etc.)      |
0xE0100000 +---------------------------+
           |   External PPB            |
0xE0040000 +---------------------------+
           |   Core Peripherals        |  <- NVIC, SCB, SysTick, DWT, ITM
           |   (Private Peripheral Bus)|
0xE0000000 +---------------------------+
           |   External device         |  <- e.g., external QSPI flash (XIP)
           |   (non-cacheable)         |
0xA0000000 +---------------------------+
           |   External RAM            |  <- SDRAM, HyperRAM (if connected)
0x60000000 +---------------------------+
           |   Peripheral region       |  <- all on-chip peripherals (GPIO, UART, etc.)
           |   (device memory,         |
           |    strongly ordered)      |
0x40000000 +---------------------------+
           |   SRAM region             |  <- on-chip SRAM (bit-band alias at 0x22000000)
0x20000000 +---------------------------+
           |   Code region             |  <- Flash (XIP), ROM bootloader
           |   (execute-in-place)      |
0x00000000 +---------------------------+
```

### STM32F4 Specific Example

```
0xE000E000  SysTick, NVIC, SCB, MPU
0x40023C00  RCC (clock control)
0x40023000  Flash interface register
0x40020000  DMA2
0x4001C000  SDIO
0x40013800  USART1
0x40013000  SPI1
0x40012000  ADC1/2/3
0x40011400  SYSCFG, EXTI
0x40010000  TIM8, TIM1
...
0x40007400  DAC
0x40005400  I2C1
0x40004400  USART2
0x40003800  SPI2/I2S2
...
0x40000000  TIM2
0x20020000  CCM RAM (64 KB, CPU-only, no DMA)
0x20000000  SRAM1+SRAM2 (128 KB)
0x08000000  Flash (up to 1 MB, execute-in-place)
0x1FFF0000  System memory (factory bootloader)
0x00000000  Aliased to flash or SRAM depending on BOOT pins
```

---

## 5. Startup Sequence

### Vector Table

The very first thing the CPU reads from address `0x00000000`:

```
Address         Content
0x00000000  ->  Initial Stack Pointer (top of SRAM)
0x00000004  ->  Reset Handler address (bit 0 set = Thumb mode)
0x00000008  ->  NMI Handler
0x0000000C  ->  HardFault Handler
0x00000010  ->  MemManage Fault Handler
0x00000014  ->  BusFault Handler
0x00000018  ->  UsageFault Handler
0x0000001C  ->  Reserved (x4)
0x0000002C  ->  SVCall Handler
0x00000030  ->  DebugMonitor Handler
0x00000034  ->  Reserved
0x00000038  ->  PendSV Handler
0x0000003C  ->  SysTick Handler
0x00000040  ->  IRQ0 Handler
0x00000044  ->  IRQ1 Handler
...
0x000001C0  ->  IRQ95 Handler   (for 96-IRQ devices)
```

In C, declared as:

```c
// startup.c
extern uint32_t _estack;  // defined by linker script

void Reset_Handler(void);
void NMI_Handler(void)        __attribute__((weak, alias("Default_Handler")));
void HardFault_Handler(void);
// ... etc

__attribute__((section(".isr_vector")))
const uint32_t g_pfnVectors[] = {
    (uint32_t)&_estack,
    (uint32_t)Reset_Handler,
    (uint32_t)NMI_Handler,
    (uint32_t)HardFault_Handler,
    // ...
    (uint32_t)USART1_IRQHandler,
    // ...
};
```

### Reset Handler

```c
// What Reset_Handler actually does (before calling main):
void Reset_Handler(void) {
    // 1. Copy .data section from Flash to SRAM
    extern uint32_t _sdata, _edata, _sidata;
    uint32_t *src = &_sidata;   // LMA: where data is stored in flash
    uint32_t *dst = &_sdata;    // VMA: where data should live in SRAM
    while (dst < &_edata)
        *dst++ = *src++;

    // 2. Zero-fill .bss section in SRAM
    extern uint32_t _sbss, _ebss;
    uint32_t *bss = &_sbss;
    while (bss < &_ebss)
        *bss++ = 0;

    // 3. Call static constructors (C++ only)
    // __libc_init_array();

    // 4. Initialize system clock (optional but common)
    SystemInit();

    // 5. Jump to main
    main();

    // 6. If main returns (shouldn't happen): infinite loop
    while (1);
}
```

### Memory Regions After Startup

```
SRAM layout at runtime:
+---------------------------+  <-- _estack (top of stack, e.g., 0x20020000)
|   Stack (grows down)      |
|   ...                     |
+---------------------------+
|   Heap (grows up)         |
|   (malloc arena)          |
+---------------------------+
|   .bss  (zeroed)          |  <-- global/static vars, uninit or init to 0
+---------------------------+
|   .data (initialized)     |  <-- global/static vars with initial values
+---------------------------+  <-- 0x20000000
```

---

## 6. Peripheral Programming: GPIO, UART, SPI, I2C

All peripherals are memory-mapped. Programming them means reading and writing specific addresses.

### GPIO — Register Level (STM32F4)

Each GPIO port has these key registers:
- **MODER**: mode select (input/output/alternate function/analog), 2 bits per pin
- **ODR**: output data register
- **IDR**: input data register
- **BSRR**: bit set/reset register (atomic set/clear without read-modify-write)
- **OSPEEDR**: output speed
- **PUPDR**: pull-up/pull-down

```c
// Enable GPIOA clock first (always required!)
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;

// Configure PA5 as output (MODER: 01 for output)
GPIOA->MODER &= ~(0x3 << (5 * 2));   // clear bits 10:11
GPIOA->MODER |=  (0x1 << (5 * 2));   // set to 01 (output)

// Set PA5 high (using BSRR — atomic, no read-modify-write needed)
GPIOA->BSRR = (1 << 5);              // write to lower 16 bits = set

// Clear PA5 (write to upper 16 bits of BSRR)
GPIOA->BSRR = (1 << (5 + 16));       // write to upper 16 bits = reset

// Read PA0 as input
GPIOA->MODER &= ~(0x3 << 0);         // 00 = input mode
uint32_t btn = (GPIOA->IDR >> 0) & 1;
```

### UART — Register Level (STM32F4 USART)

```c
// Minimal USART1 init at 115200 baud, 72 MHz APB2 clock
// 1. Enable clocks
RCC->APB2ENR |= RCC_APB2ENR_USART1EN;
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;

// 2. Configure PA9 (TX) and PA10 (RX) as Alternate Function 7
GPIOA->MODER  |=  (0x2 << (9*2)) | (0x2 << (10*2));   // AF mode
GPIOA->AFR[1] |=  (7  << ((9-8)*4)) | (7 << ((10-8)*4)); // AF7 = USART1

// 3. Set baud rate: BRR = f_clk / baud = 72000000 / 115200 = 625
USART1->BRR = 625;

// 4. Enable TX, RX, and UART
USART1->CR1 = USART_CR1_TE | USART_CR1_RE | USART_CR1_UE;

// Transmit a byte
void uart_send_byte(uint8_t b) {
    while (!(USART1->SR & USART_SR_TXE));   // wait until TX buffer empty
    USART1->DR = b;
}

// Receive a byte (blocking)
uint8_t uart_recv_byte(void) {
    while (!(USART1->SR & USART_SR_RXNE));  // wait until RX not empty
    return (uint8_t)USART1->DR;
}
```

### SPI — Register Level (STM32F4)

SPI1 in master mode, CPOL=0, CPHA=0, 8-bit, software NSS:

```c
// 1. Enable clocks
RCC->APB2ENR |= RCC_APB2ENR_SPI1EN;
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOAEN;

// 2. PA5=SCK, PA6=MISO, PA7=MOSI — configure as AF5
GPIOA->MODER  |= (0x2<<10)|(0x2<<12)|(0x2<<14);
GPIOA->AFR[0] |= (5<<20)|(5<<24)|(5<<28);  // AF5 for SPI1

// PA4 = NSS as manual GPIO output
GPIOA->MODER  |= (0x1 << 8);    // output
GPIOA->BSRR    = (1 << 4);      // NSS high (deselect)

// 3. Configure SPI1
SPI1->CR1 = SPI_CR1_MSTR          // master mode
          | (3 << SPI_CR1_BR_Pos)  // fPCLK/16
          | SPI_CR1_SSM            // software slave management
          | SPI_CR1_SSI;           // internal NSS high
SPI1->CR1 |= SPI_CR1_SPE;         // enable SPI

// Transmit/receive one byte
uint8_t spi_transfer(uint8_t tx) {
    while (!(SPI1->SR & SPI_SR_TXE));     // wait TX empty
    SPI1->DR = tx;
    while (!(SPI1->SR & SPI_SR_RXNE));    // wait RX not empty
    while (SPI1->SR & SPI_SR_BSY);        // wait not busy
    return (uint8_t)SPI1->DR;
}

// Full transaction
void spi_read_reg(uint8_t reg, uint8_t *buf, int len) {
    GPIOA->BSRR = (1 << (4 + 16));  // NSS low (select)
    spi_transfer(reg | 0x80);        // send read command
    for (int i = 0; i < len; i++)
        buf[i] = spi_transfer(0xFF); // clock in data
    GPIOA->BSRR = (1 << 4);         // NSS high (deselect)
}
```

### I2C — Register Level (STM32F4)

I2C is more complex due to START/STOP conditions and ACK/NACK handling:

```c
// I2C1 at 100 kHz (standard mode), 36 MHz APB1 clock
RCC->APB1ENR |= RCC_APB1ENR_I2C1EN;
RCC->AHB1ENR |= RCC_AHB1ENR_GPIOBEN;

// PB6 = SCL, PB7 = SDA — open-drain, AF4
GPIOB->MODER  |= (0x2<<12)|(0x2<<14);
GPIOB->OTYPER |= (1<<6)|(1<<7);          // open-drain
GPIOB->AFR[0] |= (4<<24)|(4<<28);        // AF4

// Reset and configure I2C1
I2C1->CR1 |= I2C_CR1_SWRST;
I2C1->CR1 &= ~I2C_CR1_SWRST;
I2C1->CR2  = 36;                          // APB1 freq in MHz
I2C1->CCR  = 180;                         // 36MHz / (2 * 100kHz) = 180
I2C1->TRISE = 37;                         // (1000ns / (1/36MHz)) + 1
I2C1->CR1 |= I2C_CR1_PE;                 // enable I2C

// Write one byte to a register
void i2c_write(uint8_t dev_addr, uint8_t reg, uint8_t data) {
    // START
    I2C1->CR1 |= I2C_CR1_START;
    while (!(I2C1->SR1 & I2C_SR1_SB));
    // Send address (write direction)
    I2C1->DR = dev_addr << 1;
    while (!(I2C1->SR1 & I2C_SR1_ADDR));
    (void)I2C1->SR2;  // clear ADDR flag by reading SR2
    // Send register
    I2C1->DR = reg;
    while (!(I2C1->SR1 & I2C_SR1_TXE));
    // Send data
    I2C1->DR = data;
    while (!(I2C1->SR1 & I2C_SR1_BTF));
    // STOP
    I2C1->CR1 |= I2C_CR1_STOP;
}
```

---

## 7. Interrupts and NVIC

### Exception Entry Mechanism

When an interrupt fires, the Cortex-M hardware **automatically** pushes 8 registers onto the stack (hardware context save):

```
Before exception:       SP points here
                        |  xPSR      |  <- pushed last (top of exception frame)
                        |  PC        |  <- return address
                        |  LR        |  <- original link register
                        |  R12       |
                        |  R3        |
                        |  R2        |
                        |  R1        |
                        |  R0        |  <- pushed first (new SP points here)
                        SP points here after push
```

The CPU then jumps to the ISR. On return, `BX LR` with a special EXC_RETURN value triggers the hardware to pop the frame and resume the preempted context.

### Writing an ISR

```c
// ISR for USART1 (name must match the vector table entry exactly)
void USART1_IRQHandler(void) {
    if (USART1->SR & USART_SR_RXNE) {
        // Read clears the RXNE flag
        uint8_t byte = (uint8_t)USART1->DR;
        ring_buffer_push(&uart_rx_buf, byte);
    }
    if (USART1->SR & USART_SR_TXE) {
        uint8_t byte;
        if (ring_buffer_pop(&uart_tx_buf, &byte)) {
            USART1->DR = byte;
        } else {
            // No more data: disable TXE interrupt to stop re-entering
            USART1->CR1 &= ~USART_CR1_TXEIE;
        }
    }
}

// Enable USART1 RX interrupt
USART1->CR1 |= USART_CR1_RXNEIE;
NVIC_SetPriority(USART1_IRQn, 6);
NVIC_EnableIRQ(USART1_IRQn);
```

### BASEPRI — Masking Interrupts

Instead of disabling all interrupts (CPSID I), BASEPRI masks interrupts below a threshold priority:

```c
// Critical section: mask interrupts with priority >= 5 (lower number = higher priority)
// Interrupts with priority 0-4 still fire (e.g., real-time safety interrupts)
__set_BASEPRI(5 << (8 - __NVIC_PRIO_BITS));  // shift to upper bits

// ... critical section ...

__set_BASEPRI(0);  // unmask all
```

FreeRTOS uses BASEPRI for its critical sections on Cortex-M3/M4 — it only masks interrupts that call FreeRTOS API (those with priority >= `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY`). Time-critical ISRs at higher priority are never masked.

### Critical Sections in Bare-Metal

```c
// Option 1: Disable all interrupts
uint32_t primask = __get_PRIMASK();
__disable_irq();    // CPSID I — sets PRIMASK bit 0
// ... critical section ...
__set_PRIMASK(primask);  // restore previous state (not just enable)

// Option 2: Use BASEPRI (Cortex-M3/M4 only, preferred for RTOS)
uint32_t basepri = __get_BASEPRI();
__set_BASEPRI(CRITICAL_SECTION_PRIORITY);
// ... critical section ...
__set_BASEPRI(basepri);
```

Always **save and restore** rather than unconditionally enable — you might be called from within another critical section.

---

## 8. DMA

### Why DMA?

Without DMA, the CPU must transfer every byte to/from a peripheral:
```
CPU reads 1024 bytes from ADC:
  for i in 0..1023:
    wait for ADC_DR ready  (burns cycles)
    buf[i] = ADC->DR        (one byte/word read)
```

With DMA, the DMA controller does the transfer independently:
```
CPU: configure DMA, start ADC, go do other work (or sleep)
DMA: reads ADC->DR, writes to buf[], 1024 times in hardware
DMA: fires interrupt when done
CPU: woken by interrupt, process data
```

### DMA Channel Configuration (STM32F4)

STM32F4 has DMA1 and DMA2, each with 8 streams. Each stream can be connected to multiple peripheral channels via a mux.

```c
// Configure DMA2, Stream0, Channel0 for ADC1 -> memory
// (must be done before enabling ADC in continuous mode)

// 1. Enable DMA2 clock
RCC->AHB1ENR |= RCC_AHB1ENR_DMA2EN;

// 2. Disable stream before configuring
DMA2_Stream0->CR &= ~DMA_SxCR_EN;
while (DMA2_Stream0->CR & DMA_SxCR_EN);  // wait for it to stop

// 3. Configure
DMA2_Stream0->CR =
      (0 << DMA_SxCR_CHSEL_Pos)   // Channel 0 (ADC1)
    | DMA_SxCR_MSIZE_0             // memory data size: 16-bit (halfword)
    | DMA_SxCR_PSIZE_0             // peripheral data size: 16-bit
    | DMA_SxCR_MINC                // memory address increment after each transfer
    | DMA_SxCR_CIRC                // circular mode: restart automatically
    | DMA_SxCR_TCIE;               // transfer complete interrupt enable

DMA2_Stream0->NDTR = SAMPLES;      // number of transfers
DMA2_Stream0->PAR  = (uint32_t)&ADC1->DR;    // peripheral address
DMA2_Stream0->M0AR = (uint32_t)adc_buf;       // memory address

// 4. Enable stream
DMA2_Stream0->CR |= DMA_SxCR_EN;

// 5. Enable ADC DMA requests
ADC1->CR2 |= ADC_CR2_DMA | ADC_CR2_DDS;  // DDS: don't disable DMA after one transfer
```

### Circular DMA for ADC Streaming

With `DMA_SxCR_CIRC` set, the DMA automatically restarts from `M0AR` after `NDTR` transfers. Useful for continuous ADC sampling:

```c
// Double-buffer via half-transfer and full-transfer interrupts
// HTIE = half transfer interrupt enable
DMA2_Stream0->CR |= DMA_SxCR_HTIE | DMA_SxCR_TCIE;

void DMA2_Stream0_IRQHandler(void) {
    if (DMA2->LISR & DMA_LISR_HTIF0) {
        DMA2->LIFCR = DMA_LIFCR_CHTIF0;   // clear flag
        process_samples(&adc_buf[0], SAMPLES/2);  // first half ready
    }
    if (DMA2->LISR & DMA_LISR_TCIF0) {
        DMA2->LIFCR = DMA_LIFCR_CTCIF0;   // clear flag
        process_samples(&adc_buf[SAMPLES/2], SAMPLES/2);  // second half ready
    }
}
```

This ping-pong pattern gives continuous uninterrupted acquisition with zero CPU load during transfer.

---

## 9. RTOS Concepts and FreeRTOS

### Core RTOS Concepts

```
Scheduler
    |
    +-- Task 1 (priority 3)  [RUNNING]   <- highest ready-to-run priority
    +-- Task 2 (priority 2)  [BLOCKED]   <- waiting for mutex
    +-- Task 3 (priority 1)  [READY]     <- runnable but preempted
    +-- Task 4 (priority 1)  [SUSPENDED] <- explicitly suspended
    +-- Idle Task (priority 0) [READY]   <- always runs when nothing else can
```

| Object | Purpose |
|--------|---------|
| **Task** | Independent thread of execution with its own stack |
| **Queue** | FIFO buffer for passing data between tasks (or ISR to task) |
| **Semaphore** | Signaling between tasks; counting or binary |
| **Mutex** | Mutual exclusion with priority inheritance |
| **Event Group** | Multiple flag bits; tasks wait for any/all bits |
| **Timer** | Software timer; callback in timer task context |
| **Notification** | Lightweight per-task notification (faster than semaphore) |

### FreeRTOS Task Creation

```c
#include "FreeRTOS.h"
#include "task.h"
#include "queue.h"

// Task function signature
void led_task(void *pvParameters) {
    (void)pvParameters;  // suppress unused warning
    while (1) {
        GPIOA->BSRR = (1 << 5);           // LED on
        vTaskDelay(pdMS_TO_TICKS(500));    // block for 500 ms (not busy-wait)
        GPIOA->BSRR = (1 << (5 + 16));    // LED off
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

void sensor_task(void *pvParameters) {
    QueueHandle_t queue = (QueueHandle_t)pvParameters;
    while (1) {
        int reading = read_adc();
        xQueueSend(queue, &reading, portMAX_DELAY);  // block if queue full
        vTaskDelay(pdMS_TO_TICKS(10));               // 100 Hz
    }
}

int main(void) {
    hw_init();

    QueueHandle_t q = xQueueCreate(16, sizeof(int));

    xTaskCreate(led_task,
                "LED",
                128,          // stack size in words (512 bytes)
                NULL,         // task parameter
                2,            // priority
                NULL);        // task handle (not needed here)

    xTaskCreate(sensor_task, "Sensor", 256, (void*)q, 3, NULL);

    vTaskStartScheduler();  // never returns (starts SysTick, PendSV, idle task)
    while (1);
}
```

### Queue: ISR to Task Communication

```c
// In ISR (use FromISR variants — never block in ISR!)
void USART1_IRQHandler(void) {
    if (USART1->SR & USART_SR_RXNE) {
        uint8_t byte = (uint8_t)USART1->DR;
        BaseType_t higher_priority_task_woken = pdFALSE;
        xQueueSendFromISR(uart_queue, &byte, &higher_priority_task_woken);
        portYIELD_FROM_ISR(higher_priority_task_woken);  // yield if a task unblocked
    }
}

// In task
void uart_rx_task(void *arg) {
    uint8_t byte;
    while (1) {
        if (xQueueReceive(uart_queue, &byte, portMAX_DELAY) == pdTRUE) {
            process_byte(byte);
        }
    }
}
```

### Priority Inversion and Mutex

Priority inversion: Low-priority task holds a resource that a high-priority task needs. The high-priority task is blocked. Medium-priority task runs (it doesn't need the resource), starving the high-priority task.

```
Time -->
Low     [acquire mutex][running............][release]
Medium  [              ][runs — blocks High!         ]
High    [        ][BLOCKED waiting for mutex................][runs]
```

FreeRTOS mutexes implement **priority inheritance**: when a high-priority task blocks on a mutex held by a low-priority task, the low-priority task temporarily runs at the high-priority task's priority until it releases the mutex.

```c
SemaphoreHandle_t mutex = xSemaphoreCreateMutex();  // has priority inheritance

// In any task:
xSemaphoreTake(mutex, portMAX_DELAY);
// ... critical section ...
xSemaphoreGive(mutex);
```

Note: Do NOT use mutex from ISR context. Use binary semaphores for ISR signaling.

---

## 10. Power Management

### Cortex-M Sleep Modes

The processor has two sleep instructions:

```c
__WFI();  // Wait For Interrupt: sleep until any enabled interrupt fires
__WFE();  // Wait For Event: sleep until event (interrupt or SEV instruction)
```

### STM32 Power Modes

```
Active (Run)
    |   __WFI() / __WFE()
    v
Sleep                <- CPU stopped, peripherals and clocks running
    |   SLEEPDEEP=1, PDDS=0
    v
Stop                 <- CPU + most clocks off, SRAM retained, wakeup via EXTI/RTC
    |   SLEEPDEEP=1, PDDS=1
    v
Standby              <- Almost everything off, only RTC/backup domain alive
                        ~2 µA typical; wakeup via WKUP pin or RTC alarm
```

```c
// Enter Stop mode (STM32F4)
// 1. Clear wakeup flag
PWR->CR |= PWR_CR_CWUF;

// 2. Select Stop mode (not standby)
PWR->CR &= ~PWR_CR_PDDS;

// 3. Enable voltage regulator in low-power mode in stop
PWR->CR |= PWR_CR_LPDS;

// 4. Set SLEEPDEEP bit in SCB
SCB->SCR |= SCB_SCR_SLEEPDEEP_Msk;

// 5. Execute WFI
__DSB();   // complete all pending memory accesses
__WFI();   // enter Stop mode — execution resumes here on wakeup

// After wakeup: HSI oscillator is running; reinit PLL/clocks
SCB->SCR &= ~SCB_SCR_SLEEPDEEP_Msk;
SystemClock_Config();  // restore clock tree
```

### Clock Gating

Every peripheral has a clock enable bit in RCC. Disable clocks to peripherals you are not using:

```c
// Disable peripherals not in use (reduces ~0.5-2 mA per peripheral)
RCC->APB1ENR &= ~(RCC_APB1ENR_TIM2EN | RCC_APB1ENR_TIM3EN);
RCC->APB2ENR &= ~RCC_APB2ENR_ADC1EN;
```

### Tickless Idle in FreeRTOS

Standard FreeRTOS wakes up every tick (1 ms default) to check for work, wasting power. Tickless idle:

1. Before entering idle, scheduler calculates time until next wakeup
2. Reprograms SysTick for that duration (or uses RTC)
3. Calls `__WFI()` to sleep
4. On wakeup, adjusts tick count by elapsed time

Enable: `#define configUSE_TICKLESS_IDLE 1` in FreeRTOSConfig.h

---

## 11. Bootloader Design

### How Bootloaders Work

On reset, the CPU jumps to address `0x00000000` (or its alias). The MCU's internal "system memory" at `0x1FFF0000` contains a factory ROM bootloader (DFU over USB, UART, etc.). User bootloaders live at the start of flash (`0x08000000`).

```
Flash layout with bootloader:

0x08000000  +---------------------------+
            |   Bootloader (16 KB)      |  <- vector table here
0x08004000  +---------------------------+
            |   Application (240 KB)    |  <- app vector table here
0x0803FFFF  +---------------------------+
```

### Boot Decision Flow

```
Reset
  |
  v
Execute Reset_Handler at 0x08000000 (bootloader)
  |
  v
Check "enter bootloader" condition:
  - Magic value in backup register?
  - Boot pin (GPIO) pulled low?
  - No valid application (CRC fail)?
  |
  +-- Yes: run bootloader protocol (UART/CAN/USB)
  |
  +-- No: validate application
        |
        +-- CRC OK? Jump to application
        |
        +-- CRC FAIL: signal error, wait for new firmware
```

### Jumping to Application

The bootloader must set up the application's vector table and stack pointer before jumping:

```c
typedef void (*app_entry_t)(void);

void jump_to_application(uint32_t app_addr) {
    // 1. Validate: check that the app's stack pointer is in SRAM
    uint32_t sp = *(uint32_t *)app_addr;
    if ((sp & 0x2FFE0000) != 0x20000000) {
        // Invalid — no app programmed
        return;
    }

    // 2. Disable all interrupts and peripherals
    __disable_irq();
    SysTick->CTRL = 0;
    // Reset all peripherals the bootloader used...

    // 3. Set vector table offset register to app's vector table
    SCB->VTOR = app_addr;

    // 4. Set stack pointer
    __set_MSP(sp);

    // 5. Get app's reset handler address and jump
    app_entry_t app_reset = (app_entry_t)(*(uint32_t *)(app_addr + 4));
    __enable_irq();
    app_reset();  // never returns
}

// Usage:
jump_to_application(0x08004000);
```

### CRC for Firmware Validation

```c
// STM32 has a hardware CRC32 unit
uint32_t compute_firmware_crc(uint32_t *data, uint32_t len_words) {
    RCC->AHB1ENR |= RCC_AHB1ENR_CRCEN;
    CRC->CR = CRC_CR_RESET;  // reset to 0xFFFFFFFF
    for (uint32_t i = 0; i < len_words; i++)
        CRC->DR = data[i];
    return CRC->DR;
}

// Firmware header appended at end of flash:
typedef struct {
    uint32_t magic;      // 0xDEADBEEF
    uint32_t version;
    uint32_t length;     // in bytes
    uint32_t crc32;      // CRC of everything before this field
} FirmwareHeader;
```

### Firmware Update over UART (XMODEM sketch)

```c
// Simplified UART firmware update state machine
void bootloader_uart_update(void) {
    uint32_t write_addr = APP_FLASH_START;
    uint8_t  buf[128];

    uart_send_byte('C');  // XMODEM: invite sender with CRC mode

    while (1) {
        uint8_t hdr = uart_recv_timeout(1000);
        if (hdr == SOH) {             // start of 128-byte packet
            recv_packet(buf, 128);
            if (verify_crc(buf)) {
                flash_unlock();
                flash_write(write_addr, buf, 128);
                write_addr += 128;
                uart_send_byte(ACK);
            } else {
                uart_send_byte(NAK);
            }
        } else if (hdr == EOT) {      // end of transmission
            uart_send_byte(ACK);
            break;
        }
    }
    flash_lock();
    jump_to_application(APP_FLASH_START);
}
```

---

## 12. Linker Scripts

The linker script (`*.ld`) tells the linker how to map sections to physical memory addresses.

### Structure

```ld
/* stm32f4.ld — minimal linker script for STM32F411 */

/* 1. Memory regions: name (attributes) : ORIGIN = addr, LENGTH = size */
MEMORY
{
  FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
  SRAM  (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}

/* 2. Entry point symbol */
ENTRY(Reset_Handler)

/* 3. Section placement */
SECTIONS
{
  /* .text: code goes into flash */
  .text :
  {
    . = ALIGN(4);
    KEEP(*(.isr_vector))   /* vector table MUST be first */
    *(.text)               /* code from all object files */
    *(.text*)
    *(.rodata)             /* read-only data (string literals, const) */
    *(.rodata*)
    . = ALIGN(4);
    _etext = .;            /* end of text — used by startup to copy .data */
  } >FLASH

  /* .data: initialized globals — stored in flash, copied to SRAM at startup */
  .data :
  {
    . = ALIGN(4);
    _sdata = .;            /* VMA start (SRAM address) */
    *(.data)
    *(.data*)
    . = ALIGN(4);
    _edata = .;            /* VMA end */
  } >SRAM AT> FLASH        /* VMA = SRAM, LMA = FLASH */

  /* LMA (load address) of .data in flash — needed by startup */
  _sidata = LOADADDR(.data);

  /* .bss: uninitialized globals — zeroed at startup, no flash storage */
  .bss :
  {
    . = ALIGN(4);
    _sbss = .;
    *(.bss)
    *(.bss*)
    *(COMMON)              /* uninitialized externals (C's "common" symbols) */
    . = ALIGN(4);
    _ebss = .;
  } >SRAM

  /* Stack at top of SRAM */
  ._stack :
  {
    . = ALIGN(8);
    . = . + 0x400;         /* 1 KB minimum stack */
    . = ALIGN(8);
    _estack = .;           /* initial stack pointer (grows downward from here) */
  } >SRAM

  /* Heap (optional — if using malloc) */
  ._heap :
  {
    . = ALIGN(8);
    _sheap = .;
    . = . + 0x1000;        /* 4 KB heap */
    _eheap = .;
  } >SRAM
}
```

### Understanding VMA vs LMA

- **VMA (Virtual Memory Address)**: where the linker assumes the section will be at runtime
- **LMA (Load Memory Address)**: where the section actually lives in the binary (flash)

For `.data`:
- LMA: in flash (stored there by programmer)
- VMA: in SRAM (accessed there at runtime)
- Startup code copies from LMA to VMA

```
FLASH:
  0x08000000  [.text (code)]
  0x0800ABCD  [.data LMA — initial values stored here]

SRAM at runtime:
  0x20000000  [.data VMA — running values here, copied from flash]
  0x2000xxxx  [.bss — zeroed by startup]
  0x2001FC00  [stack — grows down from _estack]
```

### Placing Code in Specific Sections

```c
// Place a function in SRAM for faster execution (e.g., flash wait states)
__attribute__((section(".ramfunc")))
void time_critical_isr(void) {
    // executes from SRAM, no flash wait states
}

// In linker script, add:
// .ramfunc : { *(.ramfunc) } >SRAM AT> FLASH
// and copy it in startup the same way as .data

// Place a variable in a specific address (e.g., backup SRAM)
__attribute__((section(".backup_sram")))
uint32_t persistent_counter;  // survives Stop/Standby if VBAT connected
```

---

## 13. Exercises

### Easy

1. Enable the clock for GPIOC and configure PC13 as a push-pull output. Toggle it in a loop to blink the LED on a Nucleo board at 1 Hz without using any HAL functions.

2. Write a `delay_ms(uint32_t ms)` function using SysTick polling (not interrupt). Read the SysTick VAL register to measure elapsed time.

3. Read the IDR register of GPIOA to detect a button press on PA0 (with internal pull-up). Implement software debouncing.

4. Describe in detail what happens on the Cortex-M from the moment the reset pin is released to the first instruction in `main()`. Include stack pointer setup, .bss clearing, and .data copying.

### Medium

5. Implement a UART driver (TX and RX) using interrupts and ring buffers. The API should be:
   - `void uart_init(uint32_t baud)`
   - `void uart_write(const uint8_t *buf, size_t len)` (non-blocking, returns when queued)
   - `size_t uart_read(uint8_t *buf, size_t len)` (non-blocking, returns bytes available)

6. Configure SPI1 to communicate with a MEMS accelerometer (e.g., LIS3DSH on STM32F4-Discovery). Read the WHO_AM_I register (should return 0x3F). Then read the X/Y/Z acceleration values continuously.

7. Configure TIM3 in PWM mode to generate a 50 Hz signal with variable duty cycle on PA6. Implement a function `void servo_set_angle(int degrees)` that maps 0-180 degrees to 1 ms - 2 ms pulse width.

8. Write a FreeRTOS project with:
   - A "sensor" task (priority 3) that reads ADC every 10 ms and sends to a queue
   - A "processor" task (priority 2) that receives from queue and computes moving average
   - A "display" task (priority 1) that sends result over UART every 100 ms
   Use a mutex to protect the UART.

9. Configure DMA for SPI TX to send 256 bytes without CPU involvement. Use the TC (transfer complete) interrupt to signal a semaphore. Measure CPU utilization with and without DMA using a GPIO toggle.

### Hard

10. Write a complete minimal bootloader for STM32F4 that:
    - Checks if a "magic" value is in RTC backup register 0
    - If yes: receives a new firmware binary over UART (XMODEM-CRC), writes to flash, verifies CRC, clears magic, resets
    - If no: validates the CRC of the application in flash, jumps to it
    - Handle all flash programming errors

11. Implement a software I2C master in C that works on any two GPIO pins. It must support:
    - 7-bit addressing
    - Register read and write
    - Clock stretching detection (timeout)
    - Repeated START condition for combined write-then-read transactions

12. Design and implement a memory protection scheme using the MPU:
    - Bootloader region: read-only by application
    - Application stack: no execute, read-write, triggers MemManage fault on overflow
    - Peripheral region: no execute, device memory
    Write a MemManage fault handler that logs the faulting address and resets the system.

13. Implement priority inversion protection manually without using FreeRTOS mutexes: use binary semaphores and manually boost task priorities. Demonstrate (with GPIO traces on a logic analyzer) that the high-priority task's deadline is met with and without the fix.

---

## 14. Key Takeaways

- **Everything is memory-mapped**: in embedded systems, configuring a peripheral means writing to a register at a specific address. There is no magic — just structured bit manipulation.

- **The startup sequence matters**: before `main()` runs, the reset handler must copy `.data` from flash to SRAM and zero `.bss`. If this does not happen, globals have garbage values.

- **Interrupts require precise setup**: enable the peripheral interrupt, configure NVIC priority, enable NVIC. In the ISR, clear the flag before returning. Always use `FromISR` variants of RTOS API in ISRs.

- **The NVIC priority numbering is backwards from intuition**: lower number = higher priority. Priority 0 preempts priority 5.

- **DMA is essential for real work**: any data rate above ~10 kB/s benefits from DMA. CPU-based copying burns cycles and introduces timing jitter. Use circular DMA with half/full transfer interrupts for streaming.

- **FreeRTOS ISR rules**: never block in an ISR; use `FromISR` API variants; always pass a `pxHigherPriorityTaskWoken` and call `portYIELD_FROM_ISR` so FreeRTOS can switch tasks immediately if needed.

- **Priority inversion is a real bug**: always use mutexes (with priority inheritance) when protecting shared resources between tasks of different priorities. Binary semaphores do not have priority inheritance.

- **Linker scripts control the binary layout**: understanding VMA vs LMA is essential for placing initialized data in flash and running from SRAM. Wrong linker script = garbage data at runtime.

- **Power management requires clock discipline**: disable every peripheral clock you do not use. Use WFI/WFE and the deepest sleep mode compatible with your wakeup latency requirements.

- **Bootloaders are security-critical**: always validate firmware with a CRC (or better, a cryptographic signature) before jumping. A corrupted firmware with no validation can brick a device in the field permanently.

- **The MPU is your safety net**: in safety-critical systems, configure the MPU to catch stack overflows and wild pointer dereferences. A MemManage fault with a logged address is infinitely better than silent memory corruption.

- **Thumb-2 is always on**: on Cortex-M, you always execute Thumb-2 instructions. ARM state does not exist. All function pointers have bit 0 set (Thumb bit) but the branch target has it cleared — this is the hardware convention.

---

## References

- *The Definitive Guide to ARM Cortex-M3 and Cortex-M4 Processors* — Joseph Yiu (the authoritative reference)
- ARM Cortex-M Technical Reference Manuals: https://developer.arm.com/documentation
- STM32F4 Reference Manual (RM0090): https://www.st.com/resource/en/reference_manual/rm0090.pdf
- *Making Embedded Systems* — Elecia White (practical design patterns)
- FreeRTOS documentation: https://www.freertos.org/Documentation/RTOS_book.html
- *Programming Embedded Systems* — Michael Barr & Anthony Massa
- Zephyr RTOS: https://docs.zephyrproject.org (open-source, well-documented RTOS)
- CMSIS (ARM's hardware abstraction headers): https://github.com/ARM-software/CMSIS_5
