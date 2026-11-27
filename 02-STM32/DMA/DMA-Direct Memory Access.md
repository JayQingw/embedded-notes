*%%//以STM32F103系列为例%%*
## 一、DMA 的基本概念：为什么需要 DMA？
### 1.1 DMA 是什么？

DMA（Direct Memory Access，直接存储器访问）是一种允许硬件在**不需要 CPU 逐个搬运数据**的情况下，完成数据传输的机制。
![DMA框图](../../Attachments/DMA%E6%A1%86%E5%9B%BE.jpg)
在**没有 DMA** 时，CPU 是怎样搬运数据的？
假设我们需要通过 SPI 向 LCD 发送一个数组

```c
uint8_t data[4] = {0x11, 0x22, 0x33, 0x44};

for (int i = 0; i < 4; i++)
{
    while ((SPI1->SR & SPI_SR_TXE) == 0)
    {
        // 等待发送数据寄存器可写
    }

    *((volatile uint8_t *)&SPI1->DR) = data[i];
}

// 最后还需要等待SPI传输真正结束
```
CPU搬运执行逻辑：
![CPU搬运逻辑](../../Attachments/DMA-CPU-Transfer.svg)

DMA搬运执行逻辑：
![DMA搬运逻辑|698](../../Attachments/DMA-Hardware-Transfer.svg)


## **二、DMA 的工作原理**
### 2.1 DMA 传输需要确定什么？

- **从哪里读取数据**：源地址（Source Address）。
    
- **把数据写到哪里**：目标地址（Destination Address）。
    
- **搬运多少数据**：传输数量（Data Length）。
    
- **什么时候执行搬运**：传输触发条件（DMA Request）。

此外，还需要配置数据宽度、地址是否递增、工作模式等。

以SPI发送为例：
```c
uint8_t data[4] = {0x11, 0x22, 0x33, 0x44};
```
**源地址：**&data[0]
**目标地址：**&SPI1->DR  */%%/SPI 数据寄存器(SPI_DR)，数据寄存器对应两个缓冲区：一个用于写(发送缓冲)；另外一个用于读(接收缓冲)。写操作将数据写到发送缓冲区；读操作将返回接收缓冲区里的数据。%%*
**传输数量**：4
**触发条件**：SPI1_TX DMA Request

### 2.2 DMA Request 是怎样产生的？

SPI 内部**状态寄存器(SPI_SR)** 有一个重要标志：
`TXE`（Transmit Buffer Empty）：发送缓冲区空标志。*%%//0：发送缓冲非空；1：发送缓冲为空。%%*
当 SPI 发送缓冲区为空时，`TXE = 1`。
如果已经启用 SPI 的 TX DMA 请求功能，SPI 就能向 DMA 控制器提出传输请求。

![SPI触发DMA请求流程](../../Attachments/DMA-SPI-Request-Flow.svg)
*%%//SPI 负责提出数据需求；DMA 在获得请求后完成一次数据搬运。图中省略了总线仲裁和具体硬件时序。%%*


## 三、STM32F103 的 DMA 硬件结构与配置
### 3.1 DMA 控制器和 Channel

STM32F103C8T6 的 DMA1，包含 7 个 DMA Channel。Channel 可以理解为 DMA 控制器中相对独立的传输通道，分别具有自己的配置和状态。
STM32F103 的 DMA 请求映射主要是**固定**的，但在较新的系列中有灵活 DMAMUX 请求映射能力。
![DMA Channel映射|850](../../Attachments/DMA%20Channel%E6%98%A0%E5%B0%84.png)
![DMA1请求映像|850](../../Attachments/DMA1%E8%AF%B7%E6%B1%82%E6%98%A0%E5%83%8F.jpg)

```mermaid
flowchart LR
    A["硬件请求"] --> M["MEM2MEM 选择器<br/>(决定听谁的)"]
    B["软件触发"] --> M
    M --> E["EN 总开关<br/>(0=全断, 1=放行)"]
    E --> C["进入 DMA 通道"]
```

| DMA通道x配置寄存器(DMA_CCRx) |                                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------------------- |
| 位0                    | EN：通道开启 (Channel enable)该位由软件设置和清除。<br>0：通道不工作<br>1：通道开启                                                |
| 位14                   | MEM2MEM：存储器到存储器模式 (Memory to memory mode)该位**由软件设置和清除**。<br>0：正常外设模式 / 硬件触发；<br>1：存储器到存储器模式 / 软件触发。<br> |
*%%**`MEM2MEM = 0`：** 开关接通上方的 **“硬件请求”**。DMA 必须被动等待左侧的外设（如 `ADC1` 转换完成、`USART1_RX` 收到字节）发出脉冲信号，每收到一次硬件请求，才搬运一个数据。*

***`MEM2MEM = 1`：** 开关断开左侧所有外设的硬件请求，直接接通下方的 **“软件触发 (MEM2MEM 位)”**。因为 Flash 或 SRAM（存储器）不像 ADC/串口那样有专门的“数据就绪”硬件信号线，一旦开启该模式，只要软件把 **“通道的 EN 位”** 置 `1`，DMA 就会立即全速连续搬运数据，不需要等任何外设触发，直到传输计数器（`CNDTR`）减到 `0` 为止。%%*

### 3.2 DMA 的三个传输方向

| 方向                   | 含义      | 应用实例           |
| -------------------- | ------- | -------------- |
| Peripheral to Memory | 外设 → 内存 | ADC 采样、UART 接收 |
| Memory to Peripheral | 内存 → 外设 | SPI 发送、UART 发送 |
| Memory to Memory     | 内存 → 内存 | 数据块复制          |
需要注意：内存到内存模式可以由软件启动搬运；SPI、UART 等外设传输通常需要对应外设提供 DMA 请求。

### 3.3 DMA 配置参数的含义

| 参数                          | SPI1 TX 配置                 | 作用                               |
| --------------------------- | -------------------------- | -------------------------------- |
| ***Direction***             | ***Memory To Peripheral*** | ***内存向 SPI 发送数据***               |
| ***Mode***                  | ***Normal/Circular***      | ***发送指定数量后结束/一轮传输后自动装载传输数量及地址*** |
| ***Peripheral Increment***  | ***Disable***              | ***SPI 数据寄存器地址固定***              |
| ***Memory Increment***      | ***Enable***               | ***依次读取数组元素***                   |
| ***Peripheral Data Width*** | ***Byte***                 | ***每次向 SPI 写入 8 bit***           |
| ***Memory Data Width***     | ***Byte***                 | ***每次读取一个 8-bit 元素***            |
| ***Priority***              | ***Low / Medium***         | ***DMA 通道之间的仲裁优先级***             |
![DMA Request Settings|850](../../Attachments/DMA%20Request%20Settings.png)
Memory Data Width 为 Byte，并且 Memory Increment  Address开启，那么 DMA 每完成一次数据搬运，下一次就访问下一个字节地址。
如果数据宽度设置为 Half Word（16 bit），地址递增步长则相应变成 2 字节。

### 3.4 Normal 与 Circular 的区别
**Normal 模式**                                                     **Circular 模式**
![Normal模式](../../Attachments/DMA-Mode-Normal.svg) ![Circular模式](../../Attachments/DMA-Mode-Circular.svg)
Normal 模式下，传输计数减为 0 后本次 DMA 传输结束。想继续搬运数据，需要软件重新配置或启动传输。
Circular 模式下（**CIRC=1**），传输数量及内部使用的地址位置会在**完成一轮后自动重新装载**，随后可以继续响应传输请求。所以 Circular 并不代表 DMA 无条件、无限速地搬运数据。它**仍然需要相应的传输触发条件**。

### 3.5 DMA Priority
![[DMA Settings_Priority.excalidraw|842]]
**DMA Priority** 决定多个 DMA 通道同时请求访问资源时，DMA 控制器优先服务哪个通道。


## 四、DMA 相关寄存器及其作用
### 4.1 DMA Channel 核心寄存器

| 寄存器                | 主要作用                                  |
| ------------------ | ------------------------------------- |
| ***`DMA_CCRx`***   | 通道使能、传输方向、地址递增、数据宽度、模式、优先级、中断使能 |
| ***`DMA_CNDTRx`*** | 剩余传输数据项数量                       |
| ***`DMA_CPARx`***  | 外设地址                            |
| ***`DMA_CMARx`***  | 内存地址                            |
| ***`DMA_ISR`***    | 读取 DMA 中断及状态标志                  |
| ***`DMA_IFCR`***   | 清除 DMA 对应标志                     |
> [!info]- `DMA_CCRx` — DMA 通道 x 配置寄存器
> ![DMA_CCRx(x = 1…7)](../../Attachments/DMA_CCRx_1-7.png)
>
> | 位域 | 控制位 | 核心功能与取值 |
> | :--- | :--- | :--- |
> | `14` | **MEM2MEM** | 内存到内存：`0` 禁止 · `1` 启用 |
> | `13:12` | **PL[1:0]** | 通道优先级：`00` 低 · `01` 中 · `10` 高 · `11` 最高 |
> | `11:8` | **MSIZE / PSIZE** | 存储器 / 外设宽度：`00` 8位 · `01` 16位 · `10` 32位 |
> | `7:6` | **MINC / PINC** | 存储器 / 外设递增：`0` 固定 · `1` 递增 |
> | `5` | **CIRC** | 循环模式：`0` 单次 · `1` 循环 |
> | `4` | **DIR** | 传输方向：`0` 外设 → 内存 · `1` 内存 → 外设 |
> | `3:1` | **TEIE / HTIE / TCIE** | 错误 / 半传输 / 完成中断：`1` 使能 |
> | `0` | **EN** | 通道使能：`0` 关闭 · `1` 开启 |

> [!info]- `DMA_CNDTRx` — DMA 通道 x 传输数量寄存器 
> *![DMA_CNDTRx(x = 1…7)](../../Attachments/DMA_CNDTRx_1-7.png)*
> - **NDT[15:0]** (位 15:0): 剩余待传输数据项数量 (范围 `0 ~ 65535`)
>   - **写入限制**: 只能在通道关闭 (`DMA_CCRx` 的 `EN = 0`) 时写入。
>   - **硬件自减**: 每次数据传输后自动递减；若开启循环模式 (`CIRC = 1`)，减到 `0` 后自动重载初始值。

```c
uint8_t data[4] = {1, 2, 3, 4};
```

```mermaid
flowchart LR
    S4["CNDTR = 4<br/>(初始)"] --> S3["CNDTR = 3<br/>(搬运第一项)"]
    S3 --> S2["CNDTR = 2<br/>(搬运第二项)"]
    S2 --> S1["CNDTR = 1<br/>(搬运第三项)"]
    S1 --> S0["CNDTR = 0<br/>(搬运第四项)"]
    S0 --> TC["Transfer Complete"]
    S0 -. "CIRC = 1 自动重载" .-> S4
```
在 Normal 模式下，传输结束后可以产生 TC（Transfer Complete）标志。
*%%注意：==🟡**DMA 完成**表示已经完成了指定数量的总线数据搬运；**SPI 完成**则要求最后的数据已经通过 SPI 移位寄存器实际发送完毕。二者并不是同一时刻。%%*==

> [!info]- `DMA_CPARx` — DMA 通道 x 外设地址寄存器
> ![DMA_CPARx(x = 1…7)](../../Attachments/DMA_CPARx_1-7.png)
>
> | 位域 | 控制位 | 核心功能与限制 |
> | :--- | :--- | :--- |
> | `31:0` | **PA[31:0]** | 外设数据寄存器基地址：仅在 `EN = 0` 时可写（通道开启后只读）；按 `PSIZE` 宽度自动对齐 |

> [!info]- `DMA_CMARx` — DMA 通道 x 存储器地址寄存器
> ![DMA_CMARx(x = 1…7)](../../Attachments/DMA_CMARx_1-7.png)
>
> | 位域 | 控制位 | 核心功能与限制 |
> | :--- | :--- | :--- |
> | `31:0` | **MA[31:0]** | 存储器缓冲区基地址：仅在 `EN = 0` 时可写（通道开启后只读）；按 `MSIZE` 宽度自动对齐 |

> [!info]- `DMA_ISR` — DMA 中断状态寄存器
> ![DMA_ISR](../../Attachments/DMA_ISR.png)
>
> | 位域 | 控制位 | 核心功能与取值 |
> | :--- | :--- | :--- |
> | `27, 23, 19, 15, 11, 7, 3` | **TEIFx** | 通道 x 传输错误标志：`0` 无错误 · `1` 发生错误 |
> | `26, 22, 18, 14, 10, 6, 2` | **HTIFx** | 通道 x 半传输标志：`0` 无事件 · `1` 产生半传输事件 |
> | `25, 21, 17, 13, 9, 5, 1` | **TCIFx** | 通道 x 传输完成标志：`0` 无事件 · `1` 产生传输完成事件 |
> | `24, 20, 16, 12, 8, 4, 0` | **GIFx** | 通道 x 全局中断标志：`1` 发生 TE / HT / TC 任一事件 |
>
> *注：所有标志位均为硬件置 `1`（只读），需向 `DMA_IFCR` 对应位写 `1` 清除。*

> [!info]- `DMA_IFCR` — DMA 中断标志清除寄存器
> ![DMA_IFCR](../../Attachments/DMA_IFCR.png)
>
> | 位域 | 控制位 | 核心功能与取值 |
> | :--- | :--- | :--- |
> | `27, 23, 19, 15, 11, 7, 3` | **CTEIFx** | 清除通道 x 传输错误标志：`0` 无效 · `1` 清除 `TEIFx` |
> | `26, 22, 18, 14, 10, 6, 2` | **CHTIFx** | 清除通道 x 半传输标志：`0` 无效 · `1` 清除 `HTIFx` |
> | `25, 21, 17, 13, 9, 5, 1` | **CTCIFx** | 清除通道 x 传输完成标志：`0` 无效 · `1` 清除 `TCIFx` |
> | `24, 20, 16, 12, 8, 4, 0` | **CGIFx** | 清除通道 x 全局中断标志：`1` 一次性清除该通道全部 4 个标志 |


## 五、结合 HAL 与寄存器理解 SPI DMA 的完整执行过程

以 **STM32F103C8T6、SPI1 主机、8 位数据、DMA Normal 模式、关闭 CRC** 为例，发送下面的数组：

```c
static uint8_t data[4] = {0x11, 0x22, 0x33, 0x44};

HAL_SPI_Transmit_DMA(&hspi1, data, 4);
```

### 5.1 初始化：配置 SPI、DMA，并建立句柄关联

在 CubeMX 工程中，通常可以看到：

```c
MX_GPIO_Init();
MX_DMA_Init();
MX_SPI1_Init();
```

这些 `MX_...` 函数是 CubeMX 生成的工程初始化函数，内部再调用 HAL 函数或宏。其中，**DMA 时钟必须在访问 DMA 寄存器之前开启**。相关配置通常分布在 `MX_DMA_Init()` 和 `HAL_SPI_MspInit()` 中。[ST HAL 使用说明](https://www.st.com/resource/en/user_manual/um1850-description-of-stm32f1-hal-and-lowlayer-drivers-stmicroelectronics.pdf)

#### 5.1.1开启 DMA 时钟，配置 DMA 中断

`MX_DMA_Init()` 中的相关内容通常类似：

```c
__HAL_RCC_DMA1_CLK_ENABLE();

HAL_NVIC_SetPriority(DMA1_Channel3_IRQn, 1, 0);
HAL_NVIC_EnableIRQ(DMA1_Channel3_IRQn);
```

本例使用 **DMA1 Channel 3**，因为 STM32F103 的 `SPI1_TX` 请求固定连接到该通道。中断优先级数值只是示例，应结合工程设置。[RM0008，DMA 请求映射](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)

#### 5.1.2配置 DMA 的搬运规则

`HAL_SPI_Init(&hspi1)` 首次初始化 SPI 时，会调用底层初始化函数 `HAL_SPI_MspInit()`。其中除了 SPI 时钟、GPIO 配置，还可以包含下面的 DMA 配置：

```c
// HAL_SPI_MspInit() 中 SPI1 分支的 DMA 相关部分
hdma_spi1_tx.Instance = DMA1_Channel3;
hdma_spi1_tx.Init.Direction = DMA_MEMORY_TO_PERIPH;
hdma_spi1_tx.Init.PeriphInc = DMA_PINC_DISABLE;
hdma_spi1_tx.Init.MemInc = DMA_MINC_ENABLE;
hdma_spi1_tx.Init.PeriphDataAlignment = DMA_PDATAALIGN_BYTE;
hdma_spi1_tx.Init.MemDataAlignment = DMA_MDATAALIGN_BYTE;
hdma_spi1_tx.Init.Mode = DMA_NORMAL;
hdma_spi1_tx.Init.Priority = DMA_PRIORITY_MEDIUM;

if (HAL_DMA_Init(&hdma_spi1_tx) != HAL_OK)
{
    Error_Handler();
}

__HAL_LINKDMA(hspi, hdmatx, hdma_spi1_tx);
```

这里的 `hspi` 是 `HAL_SPI_MspInit()` 的参数，指向正在初始化的 SPI 句柄。

`hdma_spi1_tx.Init` 是内存中的配置结构体。调用 `HAL_DMA_Init()`，才会把相应参数写入 DMA 通道的 `CCR` 寄存器。[HAL DMA 初始化实现](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_dma.c)

| HAL 配置                 | 对应 `CCR` 位域              | 本例作用                 |
| ---------------------- | ------------------------ | -------------------- |
| `DMA_MEMORY_TO_PERIPH` | `DIR = 1`、使用外设请求模式 | 从内存搬向外设        |
| `DMA_PINC_DISABLE`     | `PINC = 0`         | 外设地址固定         |
| `DMA_MINC_ENABLE`      | `MINC = 1`         | 内存当前地址递增       |
| `DMA_PDATAALIGN_BYTE`  | `PSIZE = 00`       | 每次向外设写入 1 字节   |
| `DMA_MDATAALIGN_BYTE`  | `MSIZE = 00`       | 每次从内存读取 1 字节   |
| `DMA_NORMAL`           | `CIRC = 0`         | 完成指定数量后结束      |
| `DMA_PRIORITY_MEDIUM`  | `PL = 01`          | 设置 DMA 通道仲裁优先级 |

#### 5.1.3建立 SPI 句柄与 DMA 句柄之间的关联

```c
__HAL_LINKDMA(hspi, hdmatx, hdma_spi1_tx);

//可以理解为执行了：
hspi->hdmatx = &hdma_spi1_tx;
hdma_spi1_tx.Parent = hspi;

//它会让 SPI 句柄能够找到对应的 TX DMA 句柄，同时让 DMA 句柄能够找到所属的 SPI 句柄。
```

### 5.2 发起发送：HAL 先记录本次任务

应用调用：

```c
HAL_StatusTypeDef status;

status = HAL_SPI_Transmit_DMA(&hspi1, data, 4);

if (status != HAL_OK)
{
    // 本次启动未成功，进入应用自己的错误处理
    Error_Handler();
}
```

- `&hspi1`：使用哪一个 SPI。
- `data`：发送缓冲区的起始地址。
- `4`：发送的数据项数量；本例每项为 8 位。

这是非阻塞接口，启动后 CPU 可以继续执行其他任务。`HAL_OK` 表示启动成功，不能用来判断发送已经完成。[HAL SPI API 说明](https://www.st.com/resource/en/user_manual/um1850-description-of-stm32f1-hal-and-lowlayer-drivers-stmicroelectronics.pdf)

HAL 首先检查 SPI 是否处于可用状态，以及指针、数量是否有效，然后记录本次发送信息：

|SPI 句柄字段|本例含义|
|---|---|
|`State`|标记为 `BUSY_TX`|
|`pTxBuffPtr`|保存 `data` 的地址|
|`TxXferSize`|保存本次总数量 `4`|
|`TxXferCount`|初始化为 `4`|

这些字段位于 RAM 中，属于 HAL 的软件管理信息。**硬件实际剩余搬运数量要看 DMA 的 `CNDTR`；不能把软件字段当作 DMA 寄存器。**[SPI 句柄定义](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Inc/stm32f1xx_hal_spi.h)

HAL 还会设置 DMA 的完成、半完成和错误处理函数，为后续中断处理建立入口。[HAL SPI 启动实现](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_spi.c)

### 5.3 启动 DMA：把本次地址和数量写入寄存器

接下来，SPI HAL 内部调用的核心接口相当于：

```c
HAL_DMA_Start_IT(
    hspi1.hdmatx,
    (uint32_t)data,
    (uint32_t)&SPI1->DR,
    4
);
```

应用使用 `HAL_SPI_Transmit_DMA()` 时，这一步由 SPI HAL 完成。

`HAL_DMA_Start_IT()` 在 DMA 软件状态允许启动时，关闭通道、清除旧标志、设置地址与数量、使能所需中断，再开启通道。[HAL DMA 启动实现](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_dma.c)

对应到本例：

| 操作     | 寄存器变化                        | 原因             |
| ------ | ---------------------------- | -------------- |
| 关闭通道   | `CCR.EN = 0`                 | 允许配置本次传输       |
| 清除旧标志  | 向 `IFCR` 对应位写 `1`            | 清除上次遗留事件       |
| 设置目标   | `CPAR = &SPI1->DR`           | 每次写入 SPI 数据寄存器 |
| 设置源    | `CMAR = &data[0]`            | 从数组起始位置读取      |
| 设置数量   | `CNDTR = 4`                  | 搬运 4 个数据项      |
| 配置事件中断 | 设置 `TCIE`、`TEIE`，按需设置 `HTIE` | 处理完成、错误、半完成    |
| 开启通道   | `CCR.EN = 1`                 | 允许通道响应请求       |

这些使能位和清除标志宏最终都作用于 **DMA 寄存器**。**此时 DMA 已经准备好，但还需要 SPI 提供请求。**

### 5.4 打开 SPI 请求：让硬件传输开始推进

DMA 启动成功后，SPI HAL 按需设置：

```c
// SPI 未开启时，使能 SPI
__HAL_SPI_ENABLE(&hspi1);

// 允许 SPI 产生发送 DMA 请求
SET_BIT(hspi1.Instance->CR2, SPI_CR2_TXDMAEN);
```

对应两个寄存器位：

|寄存器位|作用|
|---|---|
|`SPI_CR1.SPE`|使能 SPI|
|`SPI_CR2.TXDMAEN`|允许 SPI 发出 TX DMA 请求|

`HAL_SPI_Transmit_DMA()` 随后返回。硬件可以在 `TXDMAEN` 开启、请求条件满足后立即工作，无需等待函数返回。[HAL SPI 启动顺序](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_spi.c)

软件启动过程如下，图中省略错误处理和 CRC 等分支：
```mermaid
flowchart TD
    subgraph G1["1. SPI 驱动层准备 — HAL_SPI_Transmit_DMA()"]
        direction LR
        A["应用调用<br/>HAL_SPI_Transmit_DMA()"] --> B["检查状态与参数"]
        B --> C["保存缓冲区与数量<br/>State = BUSY_TX"]
        C --> D["注册 DMA 回调函数"]
    end

    subgraph G2["2. DMA 底层配置与使能 — HAL_DMA_Start_IT()"]
        direction LR
        E["关闭通道<br/>CCR.EN = 0"] --> F["清除旧标志<br/>写 DMA_IFCR"]
        F --> G["配置地址与长度<br/>CPAR / CMAR / CNDTR"]
        G --> H["使能事件中断<br/>TCIE / HTIE / TEIE"]
        H --> I["开启通道<br/>CCR.EN = 1"]
    end

    subgraph G3["3. 触发外设请求与软硬件分流"]
        direction LR
        J["按需使能 SPI<br/>CR1.SPE = 1"] --> K["开启发送 DMA 请求<br/>CR2.TXDMAEN = 1"]
        K --> L["CPU 路径：返回 HAL_OK<br/>继续执行其他任务"]
        K -. "TXE = 1 满足后" .-> M["硬件路径：后台接管<br/>DMA 与 SPI 自动传输"]
    end

    G1 --> G2 --> G3

    style L fill:#EEF3F8,stroke:#2B579A,color:#1F2328
    style M fill:#F0FDF4,stroke:#16A34A,color:#1F2328
```
### 5.5 硬件执行：SPI 提请求，DMA 搬一项

进入硬件传输阶段后，关键是 `SPI_SR.TXE`：

- `TXE = 1`：发送缓冲区为空，可以接收下一项。
- `TXE = 0`：发送缓冲区非空，暂时不能再写。

`TXDMAEN = 1` 允许 SPI 根据发送缓冲区的状态提出 DMA 请求。

以第一次搬运为例，DMA 响应请求并获得总线访问后：

1. 从内存当前地址读取 `data[0]`，得到 `0x11`。
2. 将 `0x11` 写入 `SPI1->DR`。
3. 内存内部当前地址递增 1 字节。
4. `CNDTR` 从 `4` 减为 `3`。

写入 DR 后，发送缓冲区非空，`TXE` 清零。SPI 随后把缓冲区数据装入移位寄存器，并按 SCK 节拍发送；缓冲区腾空后，`TXE` 再次置位，推动下一次请求。[RM0008，DMA 与 SPI 发送过程](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)

```mermaid
flowchart TD
    A["通道已开启<br/>SPI 已开启 TX DMA 请求"] --> B{"发送缓冲区为空<br/>TXE = 1？"}
    B -- "否" --> C["等待 SPI 腾出发送缓冲区"]
    C --> B

    B -- "是" --> D["SPI 提出 TX DMA 请求"]
    D --> E["DMA 获得仲裁服务"]
    E --> F["从内存当前地址读取 1 字节"]
    F --> G["写入 SPI1 DR<br/>TXE 清零"]
    G --> H["内存内部当前地址递增<br/>CNDTR 减 1"]
    H --> I{"CNDTR = 0？"}

    I -- "否" --> B
    I -- "是" --> J["置位 TCIF3<br/>Normal 模式本次搬运结束"]
```

|搬运次数|读取数据|写入目标|搬运后的 `CNDTR`|
|---|---|---|---|
|1|`data[0] = 0x11`|`SPI1->DR`|`3`|
|2|`data[1] = 0x22`|`SPI1->DR`|`2`|
|3|`data[2] = 0x33`|`SPI1->DR`|`1`|
|4|`data[3] = 0x44`|`SPI1->DR`|`0`|

这里递增的是 DMA **内部当前地址**，配置的 `CMAR` 仍保留起始地址。

同时，**`TXE = 1` 不代表上一字节已经发完**：上一字节可以仍在移位寄存器中发送，而 DMA 已经向腾空的发送缓冲区填入下一字节。[RM0008，DMA 地址与 SPI 缓冲机制](https://www.st.com/resource/en/reference_manual/rm0008-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)

### 5.6 完成处理：从 DMA 中断进入 SPI HAL 回调

最后一项写入 DR 后，`CNDTR = 0`，DMA 将 `ISR.TCIF3` 置位。满足中断使能条件时，CPU 进入：

```c
void DMA1_Channel3_IRQHandler(void)
{
    HAL_DMA_IRQHandler(&hdma_spi1_tx);
}
```

**这个中断入口必须调用对应 DMA 句柄的 HAL 处理函数，完成事件才能沿 HAL 回调链继续处理。**[HAL DMA 中断用法](https://www.st.com/resource/en/user_manual/um1850-description-of-stm32f1-hal-and-lowlayer-drivers-stmicroelectronics.pdf)

`HAL_DMA_IRQHandler()` 读取状态、通过 `IFCR` 清除完成标志，并调用此前安装的完成回调。

对于 SPI TX，这个内部回调是：

```c
SPI_DMATransmitCplt()
```

该函数通过 DMA 句柄的 `Parent` 找回 SPI 句柄。在本例 Normal 模式下，它关闭 TX DMA 请求，并检查：

1. `TXE = 1`：发送缓冲区已经腾空。
2. `BSY = 0`：SPI 已经完成线路上的发送。

检查成功后，恢复 SPI 软件状态，并通知用户。[HAL SPI 完成处理实现](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_spi.c)
```mermaid
flowchart LR
    subgraph S1["01 · DMA 硬件传输"]
        direction TB
        A["最后一项写入 SPI DR"]
        B["CNDTR = 0<br/>TCIF3 = 1"]
        A --> B
    end

    subgraph S2["02 · DMA 中断处理"]
        direction TB
        C["CPU 响应 DMA 中断<br/>DMA1_Channel3_IRQHandler()"]
        D["HAL_DMA_IRQHandler()"]
        E["检查并清除完成标志"]
        C --> D --> E
    end

    subgraph S3["03 · SPI 传输收尾"]
        direction TB
        F["SPI_DMATransmitCplt()"]
        G["关闭 SPI TX DMA 请求"]
        H["等待 TXE = 1<br/>再等待 BSY = 0"]
        I{"结束检查成功<br/>且无错误？"}
        J["恢复 READY<br/>HAL_SPI_TxCpltCallback()"]
        K["记录错误并恢复状态<br/>HAL_SPI_ErrorCallback()"]
        F --> G --> H --> I
        I -- 是 --> J
        I -- 否 --> K
    end

    S1 --> S2 --> S3

    style S1 fill:#64748b0d,stroke:#94a3b8
    style S2 fill:#3b82f60d,stroke:#60a5fa
    style S3 fill:#8b5cf60d,stroke:#a78bfa
    style J fill:#22c55e15,stroke:#22c55e
    style K fill:#ef444415,stroke:#ef4444
```

因此，需要区分两个时刻：

| 时刻                                 | 表示什么               |
| ---------------------------------- | ------------------ |
| DMA 的 `TCIF3` 置位                   | 最后一项已经搬进 SPI       |
| 本例的 `HAL_SPI_TxCpltCallback()` 被调用 | HAL 已确认 SPI 正常发送结束 |

### 5.7 应用使用回调获知结果

采用默认的弱函数回调机制时，应用可以实现：

```c
static volatile uint8_t spi1_tx_done = 0;
static volatile uint8_t spi1_tx_failed = 0;

void HAL_SPI_TxCpltCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        spi1_tx_done = 1;
    }
}

void HAL_SPI_ErrorCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        spi1_tx_failed = 1;
    }
}
```

发送前先清除应用标志，再发起本次任务：

```c
spi1_tx_done = 0;
spi1_tx_failed = 0;

HAL_StatusTypeDef status =
    HAL_SPI_Transmit_DMA(&hspi1, data, 4);

if (status != HAL_OK)
{
    // 启动失败，不能等待本次发送的完成回调
    Error_Handler();
}

// CPU 继续处理其他任务
// 后续根据 spi1_tx_done / spi1_tx_failed 处理结果
```

这些回调由中断处理路径调用，适合设置标志，把较长的业务处理留给主循环或任务。若工程启用了动态回调注册，应使用对应的注册接口。[HAL SPI 回调机制](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Inc/stm32f1xx_hal_spi.h)

发送缓冲区必须在整个传输期间保持有效；在应用获知完成之前，不要覆盖其中的数据。HAL 保存缓冲区地址后，DMA 会在后续请求到来时逐项读取它。


## 六、DMA 中断与 HAL 回调的关系
### 6.1 为什么 DMA 完成后需要中断？
![[DMA-NVIC_Settings.excalidraw|842]]
#### 6.1.1 DMA 完成传输后还需要做什么？

在第五章中，我们已经知道，CPU 完成 DMA 的配置和启动后，DMA 就能够根据 SPI 外设产生的 DMA Request，自主完成数据搬运，而 CPU 可以继续执行其他程序。

假设现在要发送一个数组：
```c
uint8_t data[4] = {0x11, 0x22, 0x33, 0x44};

HAL_SPI_Transmit_DMA(&hspi1, data, 4);
```

在启动 DMA 之后，CPU、DMA、SPI 三者会并行工作。
![CPU、DMA、SPI并行工作示意](../../Attachments/CPU%E3%80%81DMA%E3%80%81SPI%E5%B9%B6%E8%A1%8C%E5%B7%A5%E4%BD%9C%E7%A4%BA%E6%84%8F.svg)
当 DMA 将最后一个数据写入 SPI 数据寄存器后，本次 DMA 搬运任务就结束了。但是**对于整个应用程序而言，还有一些工作没有完成**：

- 确认 SPI 是否真正发送完毕。
    
- 关闭 SPI 的 TX DMA 请求功能。
    
- 将 HAL 库中的 SPI 状态恢复为 READY。
    
- 拉高 LCD 的 CS 片选引脚。
    
- 启动下一次 DMA 传输，或者通知正在等待的 FreeRTOS 任务。

但是这些工作不属于DMA 控制器的职责，需要由 CPU 执行。此时 CPU 正在执行其他程序，它并不知道 DMA 什么时候完成了数据搬运。**因此，我们需要建立一种机制，让 CPU 获知 DMA 的传输结果，并执行相应的后续处理。**

#### 6.1.2 CPU 如何知道 DMA 已经完成传输？

在第四章中已经介绍过 `DMA_CNDTR` 寄存器，该寄存器记录 DMA 剩余需要搬运的数据项数量。当 DMA 完成最后一次数据搬运时，硬件会将传输完成标志 TCIF（Transfer Complete Interrupt Flag）置 1。
![DMA-CNDTR与TCIF的关系](../../Attachments/DMA-CNDTR%E4%B8%8ETCIF%E7%9A%84%E5%85%B3%E7%B3%BB.svg)
*Normal 模式下，传输计数与完成标志之间的关系。*

此时，CPU 就可以通过 TCIF 标志位判断 DMA 是否已经完成搬运。但是**标志位置位并不意味着 CPU 会主动执行相应的处理程序。** 标志位只是硬件对事件发生情况的一种记录。
为了让 CPU 获知这个事件，有两种处理方式。

**方式一：轮询 DMA 完成标志**

CPU 主动读取 TCIF 标志位，如果该标志位为 0，则表示 DMA 尚未完成；如果为 1，则说明 DMA 已经完成传输。
```c
while ((DMA1->ISR & DMA_ISR_TCIF3) == 0)
{
    // 等待 DMA 完成
}

// 执行传输完成后的处理
```
这种方式虽然将数据搬运的工作交给了 DMA，但是 CPU 仍然需要不断查询 DMA 的状态，无法充分利用 DMA 带来的并行执行能力。当然，也可以在主循环中周期性查询标志位，而不是一直阻塞等待。

**方式二：使用 DMA 完成中断**

如果开启 DMA 的传输完成中断，**当 TCIF 置 1 时**，DMA 就会向 NVIC 提出**中断请求**。CPU 不需要主动查询 DMA 的状态，而是继续执行其他程序。当 CPU 响应该中断时，再执行与 DMA 传输完成相关的处理程序。

### 6.2 DMA 中断的产生机制

DMA在什么情况下产生中断，中断请求又是如何传递给CPU的？

#### 6.2.1 DMA 的中断类型

除了传输完成以外，DMA 还存在其他需要 CPU 处理的事件。STM32F103 的每个 DMA 通道都支持以下三种中断事件：

| 中断事件                  | 状态标志位 | 中断使能位 |
| --------------------- | ----- | ----- |
| HT（Half Transfer）     | HTIF  | HTIE  |
| TC（Transfer Complete） | TCIF  | TCIE  |
| TE（Transfer Error）    | TEIF  | TEIE  |
其中，状态标志位位于 `DMA_ISR` 寄存器中，中断使能位位于对应通道的 `DMA_CCRx` 寄存器中。

- **HT：传输半完成。** 可以提前处理已经搬运完成的部分数据。
    
- **TC：传输完成。** 可以处理本次传输结果，或者启动下一次传输。
    
- **TE：传输错误。** 通知 CPU 处理 DMA 搬运过程中出现的错误。

假设现在 DMA 需要搬运 8 个数据：
![DMA-HTIF、TCIF置一条件](../../Attachments/DMA-HTIF%E3%80%81TCIF%E7%BD%AE%E4%B8%80%E6%9D%A1%E4%BB%B6.svg)
在传输过程中，DMA 可以分别产生半完成事件和完成事件。如果对应的中断已经使能，就可以通知 CPU 处理这些事件。
半完成中断在 ADC 连续采样、音频数据采集等场景中比较常见，CPU 可以处理缓冲区的前半部分，而 DMA 继续填充后半部分。

#### 6.2.2 中断标志位与中断使能位的关系

以 SPI1_TX 对应的 DMA1 Channel 3 为例：
```c
DMA1->ISR              // 包含 TCIF3
DMA1_Channel3->CCR     // 包含 TCIE
```
- `TCIF3`：记录传输完成事件是否已经发生。
    
- `TCIE`：决定是否允许该事件产生中断请求。

两者之间的关系可以用一个与门表示。
![DMA-TC中断请求](../../Attachments/DMA-TC%E4%B8%AD%E6%96%AD%E8%AF%B7%E6%B1%82.svg)

| TCIF3 | TCIE | 是否产生 TC 中断请求 |
| :---: | :--: | :----------: |
|   0   |  0   |      否       |
|   0   |  1   |      否       |
|   1   |  0   |      否       |
|   1   |  1   |      是       |

#### 6.2.3 DMA 中断请求如何传递给 CPU？

在 DMA 产生中断请求后，还需要经过 NVIC，CPU 才能进入相应的中断服务函数。
![DMA-中断传递](../../Attachments/DMA-%E4%B8%AD%E6%96%AD%E4%BC%A0%E9%80%92.svg)
因此，要让 CPU 正常响应 DMA 完成中断，除了 DMA 内部的 TCIE 使能以外，还需要使能 NVIC 中对应的中断通道。

CubeMX 通常会生成以下代码：

```c
HAL_NVIC_SetPriority(DMA1_Channel3_IRQn, 5, 0);
HAL_NVIC_EnableIRQ(DMA1_Channel3_IRQn);
```

而 DMA 内部的完成中断使能，通常由 `HAL_DMA_Start_IT()` 在启动传输时完成。

### 6.3 DMA 完成与 SPI 完成的区别

在继续讲解 HAL 中断处理流程之前，需要先解决一个问题：

**既然 DMA 已经产生了传输完成中断，为什么 HAL 不能直接通知用户 SPI 发送完成？**

这是因为 DMA 和 SPI 是两个相对独立的硬件模块，它们所负责的工作不同。

#### 6.3.1 SPI 内部的数据传输过程

回顾 SPI 的内部结构，SPI 发送数据时主要涉及两个部分：

- 发送缓冲区（Transmit Buffer）：暂存即将发送的数据，通过 SPI_DR 访问。

- 移位寄存器（Shift Register）：按照 SPI 时钟将数据逐位发送出去。
![DMA-SPI内部结构](../../Attachments/DMA-SPI%E5%86%85%E9%83%A8%E7%BB%93%E6%9E%84.svg)
***DMA 的职责到将数据写入 SPI_DR 为止，之后的数据转移和逐位发送都由 SPI 硬件完成。所以 DMA 搬运完成时，SPI 内部可能仍然存在尚未发出的数据。***

#### 6.3.2 TXE 与 BSY 标志位

为了判断 SPI 内部的数据是否已经全部发送完毕，需要使用 SPI_SR 寄存器中的两个状态标志。

|标志位|全称|含义|
|---|---|---|
|TXE|Transmit Buffer Empty|发送缓冲区为空|
|BSY|Busy Flag|SPI 是否处于忙状态|

由于发送缓冲区中的数据需要转移到移位寄存器，因此 TXE = 1 时，SPI 仍然可能正在发送数据。

![DMA发送时序图](../../Attachments/DMA%E5%8F%91%E9%80%81%E6%97%B6%E5%BA%8F%E5%9B%BE.svg)

阶段一中，DMA 已经将最后一个字节写入发送缓冲区，但 SPI 仍在发送前一个字节。阶段二中，发送缓冲区虽然为空，最后一个字节却仍在通过 MOSI 输出。只有到了阶段三，SPI 才退出忙状态。

总结以上三个阶段：

|阶段|CNDTR|TXE|BSY|
|---|---|---|---|
|DMA 完成最后一次搬运|0|0|1|
|最后一个数据进入移位寄存器|0|1|1|
|SPI 完成全部数据发送|0|1|0|

因此，在 STM32F103 的 SPI 主机发送场景下，DMA 搬运完成之后，还需要确认 TXE = 1、BSY = 0，才能正常结束本次 SPI 发送事务。这也决定了接下来 HAL 库的中断处理流程为什么需要分为 DMA 层和 SPI 层。

### 6.4 DMA 中断与 HAL 回调函数的关系

#### 6.4.1 为什么需要多层回调函数？

DMA 是一个通用的数据搬运外设，它不仅可以服务于 SPI，还可以服务于 UART、ADC、I2C 等外设。

然而，不同外设在 DMA 完成搬运后，需要执行的后续处理并不相同。
![DMA-外设完成处理](../../Attachments/DMA-%E5%A4%96%E8%AE%BE%E5%AE%8C%E6%88%90%E5%A4%84%E7%90%86.svg)
不同外设需要不同的传输完成处理逻辑。

如果将所有外设的处理逻辑都写在 DMA 中断处理函数中，就会导致 DMA 驱动与其他外设驱动高度耦合。

因此，HAL 库采用了函数指针和回调机制，将处理过程划分为三个层次：

|层次|职责|
|---|---|
|DMA 驱动层|处理 DMA 硬件事件|
|外设驱动层|处理 SPI、UART、ADC 等外设特有的工作|
|用户应用层|处理具体的业务逻辑|

每一层只完成自身职责，然后调用下一层对应的处理函数。

#### 6.4.2 HAL 如何建立 DMA 层与 SPI 层的关系？

回顾第五章，在调用 `HAL_SPI_Transmit_DMA()` 时，HAL 会配置 DMA 的回调函数。

其中包括：

```c
hspi->hdmatx->XferHalfCpltCallback = SPI_DMAHalfTransmitCplt;

hspi->hdmatx->XferCpltCallback = SPI_DMATransmitCplt;

hspi->hdmatx->XferErrorCallback = SPI_DMAError;
```

这里的 `XferCpltCallback` 是 DMA 句柄中的一个函数指针成员。

上述赋值操作并不是在调用 `SPI_DMATransmitCplt()`，而是在保存该函数的地址，告诉 DMA 驱动：当本次传输完成时，应当调用这个函数。

![DMA-回调注册](../../Attachments/DMA-%E5%9B%9E%E8%B0%83%E6%B3%A8%E5%86%8C.svg)

这样一来，DMA 驱动就不需要知道当前正在为哪个外设服务，只需要在对应事件发生时调用已经设置好的回调函数即可。

### 6.5 从 DMA 中断到用户回调的完整执行流程

当 DMA 完成数据搬运之后，CPU 将依次执行以下几个函数。

![DMA-中断回调链路](../../Attachments/DMA-%E4%B8%AD%E6%96%AD%E5%9B%9E%E8%B0%83%E9%93%BE%E8%B7%AF.svg)

![DMA-中断嵌套关系](../../Attachments/DMA-%E4%B8%AD%E6%96%AD%E5%B5%8C%E5%A5%97%E5%85%B3%E7%B3%BB.svg)

#### 6.5.1 DMA1_Channel3_IRQHandler()

`DMA1_Channel3_IRQHandler()`是 DMA1 Channel 3 对应的中断服务函数（ISR），也是 CPU 响应本次 **DMA 中断**后的**程序入口**。

CubeMX 通常会生成如下代码：

```c
void DMA1_Channel3_IRQHandler(void)
{
    HAL_DMA_IRQHandler(&hdma_spi1_tx);
}
```

由于 DMA1 Channel 3 具有 HT、TC、TE 三种中断事件，因此仅仅进入这个中断服务函数，并不能确定具体发生了哪一种事件。所以还需要调用 `HAL_DMA_IRQHandler()` 来进一步判断和处理。

#### 6.5.2 HAL_DMA_IRQHandler()

`HAL_DMA_IRQHandler()`是 HAL 库提供的通用 DMA 中断处理函数。它通过传入的 DMA 句柄找到对应的 DMA 通道，然后检查状态标志位和中断使能位，判断当前需要处理的事件。

如果本次需要处理的是 **Normal** 模式下的传输完成事件，那么它主要执行以下操作：

1. 关闭 DMA 的 TC、TE 中断使能。

2. 将 DMA 句柄的状态恢复为 READY。

3. 清除传输完成标志位。

4. 解除 DMA 句柄的软件锁。

5. 调用传输完成回调函数。

以下为关键代码的简化示意。

```c
void HAL_DMA_IRQHandler(DMA_HandleTypeDef *hdma)
{
    // 省略中断类型判断

    // 处理 Normal 模式下的 TC 事件
    hdma->State = HAL_DMA_STATE_READY;

    // 清除完成标志等收尾操作

    if (hdma->XferCpltCallback != NULL)
    {
        hdma->XferCpltCallback(hdma);
    }
}
```

由于在 DMA 启动之前，SPI HAL 已经将 `XferCpltCallback` 指向了 `SPI_DMATransmitCplt()`，所以最后一条函数指针调用实际进入的就是 SPI 层的内部完成处理函数。至此，DMA 层的主要工作已经完成。

#### 6.5.3 SPI_DMATransmitCplt()

该函数是 SPI HAL 内部使用的 DMA 发送完成回调函数。

首先需要理解它的参数：

```c
static void SPI_DMATransmitCplt(DMA_HandleTypeDef *hdma)
```

DMA 层传入的是 DMA 句柄，但当前函数需要操作 SPI 外设，因此必须先通过 DMA 句柄找到 SPI 句柄。

这就需要利用第五章介绍过的 `__HAL_LINKDMA()` 建立的关联关系。

SPI 句柄与 DMA 句柄之间建立了双向关联。

![DMA-句柄关联](../../Attachments/DMA-%E5%8F%A5%E6%9F%84%E5%85%B3%E8%81%94.svg)

因此可以通过以下代码获得 SPI 句柄：

```c
SPI_HandleTypeDef *hspi =
    (SPI_HandleTypeDef *)hdma->Parent;
```

获得 SPI 句柄后，HAL 就可以操作 SPI 外设及其软件状态。

现在回顾 6.3 中讲到的知识：DMA 完成并不意味着 SPI 完成。

所以在 Normal 模式下，`SPI_DMATransmitCplt()` 主要负责：

1. 关闭 SPI 错误中断使能。

2. 清除 TXDMAEN，关闭 SPI TX DMA 请求。

3. 调用 `SPI_EndRxTxTransaction()`，等待 TXE = 1、BSY = 0，并处理超时错误。

4. 在双线通信模式下清除 OVR 标志。

5. 将 SPI 软件传输计数清零。

6. 将 SPI 软件状态恢复为 READY。

7. 根据错误状态，调用用户的完成回调或错误回调。

![DMA-SPI完成回调](../../Attachments/DMA-SPI%E5%AE%8C%E6%88%90%E5%9B%9E%E8%B0%83.svg)

这里需要特别注意，DMA 的状态与 SPI 的状态是相互独立的：

```c
hdma_spi1_tx.State
hspi1.State
```

DMA 的状态由 DMA 层负责维护，而 SPI 的状态由 SPI 层负责维护。

所以 DMA 已经恢复 READY，并不意味着 SPI 也已经恢复 READY。

#### 6.5.4 HAL_SPI_TxCpltCallback()

前面的几个函数全部属于中断处理或驱动层的内部处理。

当 SPI HAL 确认发送正常结束、完成必要的收尾工作后，最后才调用用户回调函数：

```c
void HAL_SPI_TxCpltCallback(SPI_HandleTypeDef *hspi)
{

}
```

在默认的弱函数回调机制下，该函数由 HAL 库提供弱定义（`__weak`），用户可以在自己的代码文件中重新定义它，从而实现自定义的处理逻辑。

以之前的 LCD 项目为例：

```c
void HAL_SPI_TxCpltCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        HAL_GPIO_WritePin(
            LCD_CS_GPIO_Port,
            LCD_CS_Pin,
            GPIO_PIN_SET
        );
    }
}
```

由于进入该函数时，SPI HAL 已经确认本次 SPI 发送正常结束，因此可以安全地结束当前 LCD 片选事务（还需满足 LCD 自身的片选保持时间要求）。

除此之外，也可以在这个函数中启动下一块数据的 DMA 发送、释放二进制信号量或者发送 FreeRTOS 任务通知。

这些操作属于应用层的工作，不属于 DMA 驱动或 SPI 驱动本身的职责。

### 6.6 中断服务函数与回调函数的区别

在 HAL 库中经常遇到以下三类函数：

| 对比项           |            中断服务函数            |       HAL 中断处理函数       |            回调函数            |
| :------------ | :--------------------------: | :--------------------: | :------------------------: |
| 示例            | `DMA1_Channel3_IRQHandler()` | `HAL_DMA_IRQHandler()` | `HAL_SPI_TxCpltCallback()` |
| 调用者           |          CPU 异常响应机制          |         中断服务函数         |          HAL 内部函数          |
| 主要作用          |           进入中断处理流程           |       识别并处理硬件事件        |           处理特定事件           |
| 是否对应中断向量      |              是               |           否            |             否              |
| 是否属于普通 C 函数调用 |           不是普通调用进入           |           是            |             是              |

虽然 HAL 中断处理函数和回调函数并不是 CPU 直接进入的中断服务函数，但是它们都是在本次 ISR 的执行过程中被调用的。

因此，它们仍然处于中断上下文（Interrupt Context）中。

![DMA-中断上下文](../../Attachments/DMA-%E4%B8%AD%E6%96%AD%E4%B8%8A%E4%B8%8B%E6%96%87.svg)

这也解释了为什么在 DMA 完成回调中使用 FreeRTOS API 时，需要使用带有 `FromISR` 后缀的版本。

例如：

常见接口包括 `xSemaphoreGiveFromISR()`、`xQueueSendFromISR()`、`vTaskNotifyGiveFromISR()`。这里列出的是 API 名称，实际调用时需要传入相应参数。

同时还需要满足 FreeRTOS 对可调用内核 API 的中断优先级限制。

不能因为函数名称中没有 `IRQHandler`，就认为它已经脱离中断上下文。

### 6.7 DMA Request 与 DMA Interrupt 的区别

现在可以结合整个执行过程，重新理解第二章提到的 DMA Request 和 DMA Interrupt。

![DMA-Request与Interrupt](../../Attachments/DMA-Request%E4%B8%8EInterrupt.svg)

|对比项|DMA Request|DMA Interrupt|
|---|---|---|
|信号产生方|外设|DMA 控制器|
|信号接收方|DMA 控制器|NVIC、CPU|
|主要作用|请求搬运数据|通知 DMA 相关事件|
|SPI 发送时的触发条件|TXE 与 TXDMAEN|DMA 事件标志与中断使能|
|是否需要 CPU 参与响应|否|是|
|发生频率|通常每个数据项对应一次搬运请求|由半完成、完成、错误等事件决定|

DMA Request 解决的是硬件之间的数据搬运问题，DMA Interrupt 解决的是硬件与软件之间的事件通知问题。


## 七、HAL 状态管理与异步传输机制

要正确使用 DMA，还需要理解 HAL 的状态管理机制，以及异步传输机制对程序执行流程的影响。

### 7.1 阻塞式传输与非阻塞式传输

HAL 库通常提供三种外设数据传输接口。以 SPI 发送为例。

|传输方式|典型函数|数据搬运方式|执行方式|
|---|---|---|---|
|轮询|`HAL_SPI_Transmit()`|CPU 查询标志位并写入 SPI 数据寄存器|阻塞式|
|中断|`HAL_SPI_Transmit_IT()`|CPU 在 SPI 中断中写入数据寄存器|非阻塞式|
|DMA|`HAL_SPI_Transmit_DMA()`|DMA 响应外设请求并搬运数据|非阻塞式|

理解阻塞与非阻塞，可以先看一个问题——**调用传输函数后，程序什么时候执行下一条语句？**

#### 7.1.1 阻塞式传输（Blocking）

调用阻塞式传输函数后，当前程序执行流会停留在该函数内部，等待传输完成，或者因错误、超时而退出。

```c
static uint8_t data[4] = {0x11, 0x22, 0x33, 0x44};

HAL_StatusTypeDef status;
status = HAL_SPI_Transmit(&hspi1, data, sizeof(data), 100);

if (status == HAL_OK)
{
    // 本次 SPI 发送已经正常结束
    // 在这里执行依赖发送完成的操作
}
```

本例采用 8 位数据格式，`sizeof(data)` 对应 4 个数据项，`100` 是该阻塞接口的超时参数，单位为毫秒。

在正常完成的情况下，程序进入 `if` 时，SPI 已经完成本次发送。等待期间，当前调用一直占用执行流进行轮询，其他已使能且可响应的中断仍有机会执行。

#### 7.1.2 非阻塞式传输（Non-blocking）

非阻塞接口先检查参数和状态，再配置并启动传输，完成启动工作后即可返回。

```c
HAL_StatusTypeDef status;
status = HAL_SPI_Transmit_DMA(&hspi1, data, sizeof(data));

if (status == HAL_OK)
{
    // DMA 发送已经成功启动
    // CPU 可以继续处理其他工作，data 在传输期间应保持有效、稳定
}
```

执行到后续代码时，数据可能仍在传输。对于 DMA 方式，后续数据搬运由硬件推进，发送结果通过完成回调或错误回调通知应用。

![阻塞式与非阻塞式传输的执行时序](../../Attachments/DMA-Blocking-Nonblocking.svg)

*正常传输情况下的时序示意。较短的传输也可能在启动函数返回前完成，应用应在启动前准备好接收完成事件。*

使用非阻塞接口后，程序需要处理三个问题。

- 如何记录当前是否正在传输？
- 新请求到来时，如何保护正在进行的传输？
- 传输结束后，怎样继续执行依赖结果的操作？

HAL 的句柄状态用于管理驱动的工作阶段，应用层再通过标志、回调或任务通知安排后续操作。

### 7.2 HAL 函数的返回值

HAL 使用 `HAL_StatusTypeDef` 表示函数调用的执行结果。

```c
typedef enum
{
    HAL_OK      = 0x00U,
    HAL_ERROR   = 0x01U,
    HAL_BUSY    = 0x02U,
    HAL_TIMEOUT = 0x03U
} HAL_StatusTypeDef;
```

|返回值|含义|
|---|---|
|`HAL_OK`|本次函数调用成功|
|`HAL_ERROR`|调用失败，例如参数无效、底层启动失败|
|`HAL_BUSY`|当前资源忙碌或被锁定，无法接受本次操作|
|`HAL_TIMEOUT`|接口等待某个条件时超时|

具体接口会返回哪些值，要看该接口的实现。例如，`HAL_SPI_Transmit_DMA()` 没有应用层等待超时参数，启动之后的等待时限需要由应用自己管理。

同样返回 `HAL_OK`，不同接口对应的传输阶段也不同。

|函数|返回 `HAL_OK` 的含义|
|---|---|
|`HAL_SPI_Transmit()`|本次发送正常完成|
|`HAL_SPI_Transmit_IT()`|中断发送成功启动|
|`HAL_SPI_Transmit_DMA()`|DMA 发送成功启动|

对于异步传输，可以分两步获取结果。首先检查启动函数的返回值，确认请求是否被接受。启动成功后，再通过回调获知这笔传输的最终结果。

```c
HAL_StatusTypeDef status =
    HAL_SPI_Transmit_DMA(&hspi1, data, sizeof(data));

if (status == HAL_BUSY)
{
    // 本次请求尚未启动，保存请求，等外设可用后再提交
}
else if (status != HAL_OK)
{
    // 启动失败，记录并处理本次错误
}
else
{
    // 启动成功，后续由完成回调或错误回调报告结果
}
```

即使启动返回 `HAL_OK`，后续也可能发生 DMA 搬运错误或 SPI 收尾错误。应用需要同时处理成功和失败两条路径。

### 7.3 HAL 句柄与状态管理

#### 7.3.1 为什么 HAL 需要维护状态变量？

DMA 启动函数返回后，CPU 可以立即再次调用发送函数。如果此时重新配置仍在工作的 DMA 通道，就可能覆盖当前的缓冲区地址和传输数量。

HAL 因此需要记录驱动当前所处的阶段，并在接受新请求前检查状态。这些信息保存在 RAM 中的句柄里。

```c
hspi1.State           // SPI 驱动的软件状态
hdma_spi1_tx.State    // TX DMA 驱动的软件状态
```

以 `HAL_SPI_Transmit_DMA()` 为例，下面摘出状态检查与状态更新的逻辑。

```c
// 简化示意，省略参数检查、软件锁和实际启动步骤
if (hspi->State != HAL_SPI_STATE_READY)
{
    return HAL_BUSY;
}

hspi->State = HAL_SPI_STATE_BUSY_TX;

// 记录缓冲区和数量，设置 DMA 回调，启动本次发送
```

状态进入 `BUSY_TX` 后，后续发送请求会受到限制。完成处理代码执行到相应阶段时，再把 SPI 状态恢复为 `READY`。

#### 7.3.2 HAL 常见状态

各外设驱动定义自己的状态类型。以下列出 STM32F1 HAL 中 SPI 和 DMA 的状态。

|状态含义|SPI 状态|DMA 状态|
|---|---|---|
|未初始化|`HAL_SPI_STATE_RESET`|`HAL_DMA_STATE_RESET`|
|就绪|`HAL_SPI_STATE_READY`|`HAL_DMA_STATE_READY`|
|忙碌|`HAL_SPI_STATE_BUSY`|`HAL_DMA_STATE_BUSY`|
|正在发送|`HAL_SPI_STATE_BUSY_TX`|使用 `HAL_DMA_STATE_BUSY`|
|正在接收|`HAL_SPI_STATE_BUSY_RX`|使用 `HAL_DMA_STATE_BUSY`|
|正在收发|`HAL_SPI_STATE_BUSY_TX_RX`|使用 `HAL_DMA_STATE_BUSY`|
|错误状态|`HAL_SPI_STATE_ERROR`|—|
|中止过程中|`HAL_SPI_STATE_ABORT`|—|
|超时状态|—|`HAL_DMA_STATE_TIMEOUT`|

表中的“—”表示该驱动没有对应的状态枚举。STM32F1 DMA 的错误信息保存在 `ErrorCode` 等字段中，应用可通过错误回调获知结果。SPI 某些错误路径也会先恢复 `READY`，再执行错误回调，因此判断成功与否时应结合错误信息。 [DMA 句柄与状态定义](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Inc/stm32f1xx_hal_dma.h) [SPI 状态定义](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Inc/stm32f1xx_hal_spi.h)

#### 7.3.3 HAL 状态机（State Machine）

HAL 通过“检查当前状态 → 执行允许的操作 → 修改状态”管理驱动，这种设计可以理解为软件状态机。

![HAL 状态机与状态转换](../../Attachments/DMA-HAL-State-Machine.svg)

*通用状态转换示意。图中的 BUSY 表示忙碌阶段，SPI 发送时对应 BUSY_TX，异常处理包含错误和中止后的收尾。*

正常发送时，可以沿着图读出三个阶段。

1. 初始化成功，驱动进入 `READY`，可以接受新请求。
2. 启动传输，驱动进入忙碌状态，并限制冲突的操作。
3. 传输正常结束并完成收尾，驱动恢复 `READY`。

多个任务共享一个外设时，还需要由应用安排访问顺序。一次 HAL 调用之间的状态检查，无法覆盖由多次调用组成的完整通信事务，这部分在第八章展开。

### 7.4 硬件状态与软件状态

#### 7.4.1 硬件状态（Hardware State）

硬件状态反映外设实际的运行情况，通常通过寄存器中的计数值或标志位读取。

|观察项|所在位置|含义|
|---|---|---|
|`CNDTR`|DMA 通道传输数量寄存器|剩余待搬运的数据项数量|
|`TCIF3`|`DMA1->ISR`|Channel 3 发生传输完成事件|
|`TEIF3`|`DMA1->ISR`|Channel 3 发生传输错误|
|`TXE`|`SPI1->SR`|SPI 发送缓冲区为空|
|`BSY`|`SPI1->SR`|SPI 正处于忙状态|

```c
uint32_t remaining = DMA1_Channel3->CNDTR;
uint32_t dma_flags = DMA1->ISR;
uint32_t spi_flags = SPI1->SR;
```

DMA 每完成一次搬运，会推进内部地址并减少 `CNDTR`。最后一项完成后产生 `TCIF3`，这些变化由硬件完成。

#### 7.4.2 软件状态（Software State）

软件状态是句柄中的变量，需要 CPU 执行 HAL 代码进行更新。

```c
// HAL 启动发送时设置
hspi->State = HAL_SPI_STATE_BUSY_TX;

// HAL 执行相应的收尾代码后设置
hspi->State = HAL_SPI_STATE_READY;
```

这两条赋值修改的是 RAM。SPI 硬件结束发送时，仍需要 CPU 执行收尾流程，才能把句柄中的状态更新到相应阶段。

#### 7.4.3 两种状态之间的关系

硬件事件通过轮询或中断进入驱动处理流程。CPU 识别事件、完成必要的收尾后，再更新软件状态。

![硬件事件经过 HAL 处理后更新软件状态](../../Attachments/DMA-Hardware-Software-State.svg)

假设 Normal 模式下 DMA 已搬完全部数据，但 NVIC 中的 `DMA1_Channel3_IRQn` 没有使能，CPU 没有执行对应的中断处理，此时可能观察到以下结果。

|观察项|当前值|原因|
|---|---|---|
|`DMA1_Channel3->CNDTR`|`0`|硬件已完成指定数量的搬运|
|`DMA1->ISR` 中的 `TCIF3`|`1`|硬件记录了完成事件|
|`hdma_spi1_tx.State`|`HAL_DMA_STATE_BUSY`|DMA 中断收尾尚未执行|
|`hspi1.State`|`HAL_SPI_STATE_BUSY_TX`|SPI 完成处理尚未执行|

再次调用发送函数时，HAL 仍会按 `BUSY_TX` 拒绝新请求。此时应检查中断使能和回调处理链路，确认状态恢复代码能否得到执行。

### 7.5 DMA 传输过程中的状态变化

沿用前文的 SPI1 主机、8 位数据、关闭 CRC、DMA Normal 模式，一次正常发送中两个句柄的状态变化如下。

![SPI DMA 发送各阶段的句柄状态](../../Attachments/DMA-Transfer-State-Timeline.svg)

*图中记录正常完成路径，进入用户回调后尚未启动下一笔传输。*

DMA 将最后一项写入 `SPI1->DR` 后，`CNDTR` 已经减为 0。中断处理开始之前，DMA 和 SPI 的软件状态仍保留在忙碌阶段。

CPU 进入 `HAL_DMA_IRQHandler()` 后，先完成 DMA 层的处理，把 DMA 句柄恢复为 `READY`，再调用 `SPI_DMATransmitCplt()`。此时 SPI 可能还在发送最后的数据，所以 SPI 句柄暂时仍为 `BUSY_TX`。

SPI 驱动等待 `TXE = 1`、`BSY = 0` 并完成收尾后，将 SPI 状态恢复为 `READY`，最后进入用户的完成回调。 [SPI DMA 完成处理实现](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_spi.c)

**正常完成路径中的状态恢复由 HAL 负责。** 如果应用只执行下面的赋值，硬件中的 DMA 通道、外设请求和未处理事件仍然存在。

```c
// 仅修改软件变量，无法完成正在进行的传输或其收尾
hspi1.State = HAL_SPI_STATE_READY;
hdma_spi1_tx.State = HAL_DMA_STATE_READY;
```

需要主动终止传输时，应走相应的中止接口。Circular 模式会在每轮结束后重新装载并继续工作，一轮完成回调发生时，驱动通常仍保留忙碌状态，应按循环传输的生命周期管理。

### 7.6 连续调用非阻塞式传输函数

假设连续提交三组数据，第二次和第三次调用时，第一笔传输仍在进行。

```c
static uint8_t data1[4] = {0x11, 0x12, 0x13, 0x14};
static uint8_t data2[4] = {0x21, 0x22, 0x23, 0x24};
static uint8_t data3[4] = {0x31, 0x32, 0x33, 0x34};

HAL_StatusTypeDef status1 =
    HAL_SPI_Transmit_DMA(&hspi1, data1, sizeof(data1));
HAL_StatusTypeDef status2 =
    HAL_SPI_Transmit_DMA(&hspi1, data2, sizeof(data2));
HAL_StatusTypeDef status3 =
    HAL_SPI_Transmit_DMA(&hspi1, data3, sizeof(data3));
```

![前一笔传输尚未结束时连续提交请求](../../Attachments/DMA-Consecutive-Requests.svg)

在上述时序下，`status1` 为 `HAL_OK`，后两次为 `HAL_BUSY`。硬件实际执行的是第一笔传输。若第一笔结束得足够快，后续调用也可能成功，因此程序应检查每一次调用的返回值。

返回 `HAL_BUSY` 的请求需要由应用保存。等 SPI 恢复就绪后，应用再次提交这些请求，它们才有机会启动。

想按顺序发送三组数据，可以在上一组完成后启动下一组，或者把三条请求放入软件队列，由统一的传输管理逻辑依次处理。


## 八、DMA 传输管理与工程设计

实际应用中，经常需要连续发送多组数据、处理持续接收的数据，或者让多个模块共用一个外设。应用层需要在一次 DMA 传输之外，继续管理请求顺序、缓冲区和整个通信过程。

### 8.1 异步传输中的职责划分

一次完整的数据发送涉及硬件、HAL 驱动和应用三个层次。

![应用层、HAL 驱动层与硬件层的职责](../../Attachments/DMA-Application-Driver-Hardware.svg)

以发送三组数据为例，应用决定先发送哪一组，HAL 配置并启动当前这一组，DMA 和 SPI 完成实际搬运及输出。当前发送结束后，结果再沿驱动回调返回应用，由应用决定是否继续下一组。

|层次|主要负责的工作|
|---|---|
|硬件层|产生 DMA 请求、搬运数据、完成外设收发、记录硬件事件|
|HAL 驱动层|检查状态、配置与启动、处理中断、维护状态并调用回调|
|应用层|管理待发送请求、传输顺序、缓冲区、通信事务及异常恢复|

### 8.2 传输与事务的区别

#### 8.2.1 传输（Transfer）

一次传输指一段具体的数据收发。例如，下面的调用成功后，SPI 会发送 `data` 中的 4 个数据项。

```c
HAL_StatusTypeDef status =
    HAL_SPI_Transmit_DMA(&hspi1, data, 4);
```

在本例的 Normal 模式下，进入正常完成回调表示这一段 SPI 发送结束。

#### 8.2.2 事务（Transaction）

事务是应用定义的一组具有完整逻辑意义的操作，可以包括准备、一次或多次传输以及收尾。

![一个完整通信事务包含准备、多段传输和收尾](../../Attachments/DMA-Transfer-Transaction.svg)

例如，某次 LCD 写入需要先发送命令，再发送数据，并且 LCD 协议要求在这两段之间保持片选有效。完整过程可以写成下面的顺序。

```text
拉低 CS，选中 LCD
    ↓
设置 D/C 为命令状态，启动命令发送
    ↓
命令发送完成，保持 CS 为低
    ↓
设置 D/C 为数据状态，启动数据发送
    ↓
数据发送完成，满足 LCD 的片选保持时间
    ↓
拉高 CS，结束这一次 LCD 写入事务
```

这里有两次发送完成事件。第一次只表示命令已经发完，接下来还要发送数据。第二次表示最后一段数据发完，应用才可以按协议结束片选。

应用可以用一个阶段变量记录进度，在回调中根据当前阶段决定后续动作。下面是逻辑示意，实际代码还需要检查下一段启动结果并处理错误。

```text
收到命令段的完成回调
    保持 CS 为低
    切换 D/C 并启动数据段

收到最后一个数据段的完成回调
    按 LCD 时序要求拉高 CS
    通知应用整笔事务完成
```

前文单次发送后在 `HAL_SPI_TxCpltCallback()` 中拉高 CS 的例子，适用于该次发送就是事务最后一段的情况。如果一个事务被拆成多段，需要把释放片选安排在最后一段完成之后。实际片选和 D/C 时序以所用 LCD 协议为准。

### 8.3 多次 DMA 传输的管理方式

Normal 模式下，一笔传输结束后，软件需要决定何时启动下一笔。常见方式有同步等待、回调链式传输和 RTOS 任务同步。

#### 8.3.1 同步等待方式

程序启动 DMA 后，在当前执行流中等待结果，再继续发送下一组数据。

![启动 DMA 后同步等待完成再继续执行](../../Attachments/DMA-Synchronous-Wait.svg)

可以沿用第五章的完成和错误标志。以下片段采用默认弱函数回调机制，应用集中维护 SPI1 的回调。

```c
static volatile uint8_t spi1_tx_done = 0;
static volatile uint8_t spi1_tx_failed = 0;

void HAL_SPI_TxCpltCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        spi1_tx_done = 1;
    }
}

void HAL_SPI_ErrorCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        spi1_tx_failed = 1;
    }
}
```

发送前先清除旧结果，再启动 DMA。下面展示等待流程，放在一个返回 `HAL_StatusTypeDef` 的发送函数内。本例假设 SPI1 由当前执行流独占，缓冲区在传输与恢复期间持续有效。

```c
spi1_tx_done = 0;
spi1_tx_failed = 0;
uint32_t start_tick = HAL_GetTick();

HAL_StatusTypeDef status =
    HAL_SPI_Transmit_DMA(&hspi1, data, sizeof(data));

if (status != HAL_OK)
{
    return status;  // 启动失败，直接交给调用者处理
}

while ((spi1_tx_done == 0) && (spi1_tx_failed == 0))
{
    if ((uint32_t)(HAL_GetTick() - start_tick) >= 100U)
    {
        // 已启动的传输超时，先尝试中止
        status = HAL_SPI_Abort(&hspi1);
        if (status != HAL_OK)
        {
            // 调用者需继续检查、恢复外设，暂时保留缓冲区
            return status;
        }
        return HAL_TIMEOUT;
    }
}

if (spi1_tx_failed != 0)
{
    return HAL_ERROR;
}
return HAL_OK;
```

`volatile` 用于让主流程重新读取中断可能修改的标志。多任务访问同一组状态时，还需要额外的同步保护。

清除标志放在启动之前，是因为短传输的回调可能很快到来。等待过程中，DMA 中断和 HAL 时基需要能够正常运行，才能更新结果和计算超时。

这种写法便于保证先后顺序，但 `while` 查询会持续占用当前执行流。若改成主循环每轮检查一次标志，就可以在检查之间执行其他工作。

#### 8.3.2 回调链式传输（Callback Chaining）

程序先启动第一段，收到完成回调后再启动下一段，直到所有段都发送完。

![由每次完成回调启动下一段 DMA 传输](../../Attachments/DMA-Callback-Chaining.svg)

下面用两段固定数据演示回调如何推进进度。它与上一节是两种独立的示例，实际工程应把完成、错误处理统一放在同一套 SPI1 回调中。

```c
typedef enum
{
    TX_CHAIN_IDLE,
    TX_CHAIN_FIRST,
    TX_CHAIN_SECOND,
    TX_CHAIN_DONE,
    TX_CHAIN_FAILED
} TxChainState;

static volatile TxChainState tx_chain_state = TX_CHAIN_IDLE;
static uint8_t first_block[4]  = {0x11, 0x12, 0x13, 0x14};
static uint8_t second_block[4] = {0x21, 0x22, 0x23, 0x24};

// SPI1 空闲且由本模块独占时，从主流程启动一次传输链
HAL_StatusTypeDef StartTransferChain(void)
{
    if (tx_chain_state != TX_CHAIN_IDLE)
    {
        return HAL_BUSY;
    }

    tx_chain_state = TX_CHAIN_FIRST;
    HAL_StatusTypeDef status = HAL_SPI_Transmit_DMA(
        &hspi1, first_block, sizeof(first_block));

    if (status != HAL_OK)
    {
        tx_chain_state = TX_CHAIN_FAILED;
    }
    return status;
}

void HAL_SPI_TxCpltCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance != SPI1)
    {
        return;
    }

    if (tx_chain_state == TX_CHAIN_FIRST)
    {
        tx_chain_state = TX_CHAIN_SECOND;
        HAL_StatusTypeDef status = HAL_SPI_Transmit_DMA(
            hspi, second_block, sizeof(second_block));

        if (status != HAL_OK)
        {
            tx_chain_state = TX_CHAIN_FAILED;
        }
    }
    else if (tx_chain_state == TX_CHAIN_SECOND)
    {
        tx_chain_state = TX_CHAIN_DONE;
    }
}

void HAL_SPI_ErrorCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        tx_chain_state = TX_CHAIN_FAILED;
    }
}
```

第一次完成回调把阶段推进到 `TX_CHAIN_SECOND` 并启动第二段。第二次完成回调设置 `TX_CHAIN_DONE`，主流程据此执行整条链的后续操作。

本例依赖 STM32F1 SPI Normal 发送在正常完成回调之前恢复就绪的行为。阶段变量也要在调用启动函数之前更新，使回调始终能看到正确的当前段。

主流程处理 `DONE` 后可把阶段恢复为 `IDLE`。遇到 `FAILED` 时，应先处理启动失败或传输错误、确认外设和缓冲区可以重新使用，再决定重试。长时间计算和等待适合放在主流程中，回调只推进必要的状态。

回调链由应用软件管理，每一段仍采用 DMA Normal 模式。

#### 8.3.3 事件通知与任务同步

RTOS 中，可以让任务负责启动 DMA，然后阻塞等待结果。任务等待期间，调度器可以安排其他就绪任务运行。

![任务等待 DMA 结果并由中断通知唤醒](../../Attachments/DMA-Task-Notification.svg)

传输结束后，中断回调发送通知，等待任务转为就绪状态。调度器再次选中该任务时，任务继续处理结果或启动下一笔。

```text
任务
    准备缓冲区和本次等待状态
    启动 DMA，检查返回值
    等待完成或错误通知，并设置超时
    根据结果处理数据、继续发送或执行恢复

完成 / 错误回调
    记录本次结果
    通知等待任务
```

同步对象要能保存已经发生的事件。这样，即使完成回调先于任务进入等待，任务也能取得结果。二进制信号量和任务通知都可以用于这类同步。

在 DMA 中断调用的回调中，需要使用相应的 `FromISR` 接口，并满足 FreeRTOS 的中断优先级约束。任务内部再执行需要阻塞或耗时较长的工作。

#### 8.3.4 三种传输管理方式的比较

|对比项|轮询等待|回调链式传输|RTOS 任务同步|
|---|---|---|---|
|结果处理|主流程主动查询|回调推进状态|回调通知任务|
|等待时占用 CPU|持续轮询|完成事件到来时执行回调|等待任务阻塞，CPU 可运行其他任务|
|下一笔启动位置|原执行流|完成回调|任务|
|对 RTOS 的依赖|无|无|有|
|适合场景|简单顺序操作|分段顺序明确的传输|多任务系统和复杂业务处理|

### 8.4 传输请求与队列管理

固定的传输链可以事先确定段数和顺序。若多个模块在不同时间提交发送请求，就需要保存这些待处理项，并逐个安排执行。

![待发送请求进入队列并依次交给 DMA](../../Attachments/DMA-Request-Queue.svg)

图中请求 1 正在发送，请求 2、3、4 在队列中等待。当前请求处理完毕后，传输管理逻辑取出队首的请求 2，再启动下一次 DMA。

以 8 位 SPI 发送为例，一条最小请求可以保存以下信息。

```c
typedef struct
{
    uint8_t *buffer;       // 待发送数据的起始地址
    uint16_t length;       // 数据项数量，本例每项为 1 字节
} SpiTxRequest;

static uint8_t payload[4] = {0x11, 0x22, 0x33, 0x44};

SpiTxRequest request =
{
    .buffer = payload,
    .length = sizeof(payload)
};
```

实际应用还可以加入设备编号、片选控制、事务段信息和结果通知对象。请求的生产者负责提交，使用 SPI 的执行流负责取出并发送，这对应生产者—消费者模型。

队列复制上述结构体时，保存的是 `payload` 的地址和长度。实际数据仍在 `payload` 中，所以从请求入队到传输结束，这块缓冲区都需要持续有效并保持内容稳定。

队列管理还应明确几个处理规则。

- 队列已满时，向提交方返回失败或让其按约定等待。
- 取出请求后如果启动返回 `HAL_BUSY`，保留该请求或按约定退回队列。
- 一笔请求结束后，先记录其结果和处理资源归还，再推进后续请求。
- 多个任务或中断同时访问队列时，使用相应的并发保护。

### 8.5 DMA 缓冲区与数据一致性

DMA 启动之后会继续访问内存，CPU 同时也可能读写这块内存。应用需要明确哪些数据正在被 DMA 使用，以及什么时候可以重新访问或修改。

#### 8.5.1 DMA 发送缓冲区

发送时，DMA 随着外设请求逐项读取缓冲区。如果 CPU 提前修改尚未读取的部分，线路上就可能输出混合的新旧数据。

![DMA 逐项读取发送缓冲区](../../Attachments/DMA-Tx-Buffer-Access.svg)

例如，下面的修改与 DMA 读取可能发生竞争。

```c
static uint8_t tx_buffer[4] = {0x11, 0x22, 0x33, 0x44};

HAL_StatusTypeDef status =
    HAL_SPI_Transmit_DMA(&hspi1, tx_buffer, sizeof(tx_buffer));

if (status == HAL_OK)
{
    tx_buffer[2] = 0xAA;  // 有竞争风险，DMA 可能尚未读取这一项
}
```

如果 DMA 已经读过索引 2，发送的可能是 `0x33`。如果 DMA 尚未读到该位置，发送的可能变成 `0xAA`。单凭启动函数返回，无法确定这次修改的结果。

另一个需要管理的是缓冲区生命周期。

```c
void StartSend(void)
{
    uint8_t local_data[4] = {0x11, 0x22, 0x33, 0x44};

    HAL_StatusTypeDef status =
        HAL_SPI_Transmit_DMA(&hspi1, local_data, sizeof(local_data));
    (void)status;

    // 有生命周期风险，函数返回后 local_data 的存储可能被复用
}
```

异步发送可使用生命周期覆盖整个传输的静态缓冲区，或由调用者持续持有的缓冲区。普通 Normal 发送可以在正常完成回调后归还整块缓冲区，错误和超时则需要先确认硬件已经停止访问。

#### 8.5.2 DMA 接收缓冲区

接收时，DMA 把外设数据写入内存。如果 CPU 在整块写完之前就处理全部数据，可能读到本轮新数据和上一轮遗留数据。

可以利用 HT、TC 事件确定已完成的区域。以下以长度为 8 的 Circular 接收缓冲区为例。

|事件|已经写完的区域|DMA 接下来的工作|CPU 可处理的部分|
|---|---|---|---|
|HT 半完成|`buffer[0]` 至 `buffer[3]`|继续填写后半区|前半区|
|TC 本轮完成|`buffer[4]` 至 `buffer[7]`|绕回开头，开始下一轮|后半区|

```c
uint8_t rx_buffer[8];

// HT 事件后，可把前半区的处理请求交给主循环或任务
// 数据起点为 &rx_buffer[0]，数量为 4

// TC 事件后，可把后半区的处理请求交给主循环或任务
// 数据起点为 &rx_buffer[4]，数量为 4
```

Circular 模式会反复覆盖缓冲区。CPU 应在对应区域被下一轮覆盖前处理或复制完数据。如果处理速度跟不上采样速度，需要增加缓冲空间、降低数据速率或设计溢出处理。

#### 8.5.3 缓冲区所有权

缓冲区所有权用于约定当前由谁使用某块数据区域，以及什么时候把使用权交回。

![CPU 与 DMA 之间的缓冲区使用权转移](../../Attachments/DMA-Buffer-Ownership.svg)

发送时，CPU 先准备数据，提交后让 DMA 使用，确认完成或中止后再重新填充。接收时，DMA 写完一个区域后交给 CPU 处理，并约定下一次覆盖之前的处理期限。

这些访问边界需要软件维护。为缓冲区添加 `volatile` 仍然无法阻止 CPU 覆盖 DMA 正在使用的数据，程序还需遵守生命周期和使用权约定。

STM32F103 没有 D-Cache，本例重点在于访问时序和缓冲区有效期。移植到带数据缓存的处理器时，还需按该平台要求处理缓存一致性。

### 8.6 外设资源竞争与互斥访问

假设任务 A 要完成一次“发送命令 → 发送数据”的事务，任务 B 也需要使用同一个 SPI。

当 A 的命令发送完成后，HAL 可能已经恢复 `READY`。如果 B 此时成功启动，实际顺序就会变成下面这样。

![任务 B 的传输插入任务 A 的事务](../../Attachments/DMA-Transaction-Interleaved.svg)

A 原本期望命令之后紧跟自己的数据，B 的传输却插在中间。即使每一次 HAL 调用都成功，设备接收到的事务顺序也可能已经被破坏。

应用可以在整个事务期间持有 SPI 的使用权，让 A 完成命令、数据和片选收尾后，再允许 B 使用。

![保护整个事务后按顺序使用外设](../../Attachments/DMA-Transaction-Protected.svg)

因此需要同时理解三个机制。

|机制|管理的问题|
|---|---|
|HAL 状态管理|驱动当前能否执行一次底层操作|
|互斥|当前由谁使用 SPI、片选及相关配置|
|同步|正在进行的传输何时结束、结果是什么|

FreeRTOS 中可用互斥锁管理外设使用权，用信号量或任务通知等待传输结果。一个任务的顺序可以安排如下。

```text
取得 SPI 互斥锁
    选中设备，配置本次事务
    启动命令发送，等待完成或错误
    启动数据发送，等待完成或错误
    结束事务，处理片选与异常收尾
释放 SPI 互斥锁
```

互斥锁由持有它的任务释放。中断回调发送完成或错误通知，任务恢复执行后再完成业务处理和解锁。也可以让一个专用任务独占 SPI，其他任务把完整事务提交给它，统一安排顺序。

### 8.7 DMA 传输的异常处理

传输管理需要覆盖启动、运行以及等待收尾三个阶段。

|阶段|常见问题|处理依据|
|---|---|---|
|启动|外设忙、参数错误、底层启动失败|HAL 函数返回值|
|传输与驱动收尾|DMA 搬运错误、外设错误、结束条件检查失败|错误回调、句柄错误码、硬件标志|
|应用等待|完成通知缺失或未及时收到结果|应用层超时与当前状态|

![DMA 正常完成与异常处理流程](../../Attachments/DMA-Transfer-Error-Flow.svg)

#### 8.7.1 错误处理（Error Handling）

启动失败由返回值告知应用。返回 `HAL_BUSY` 时，本次请求尚未启动，之前那笔传输可能仍在进行，应用应保存待发请求并按约定重试。

已启动的传输发生错误时，HAL 可通过错误回调通知应用。下面演示回调中记录 SPI 错误信息，较长的恢复处理放在主循环或任务中。

```c
static volatile uint8_t spi1_error_pending = 0;
static volatile uint32_t spi1_error_code = HAL_SPI_ERROR_NONE;

void HAL_SPI_ErrorCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        spi1_error_code = HAL_SPI_GetError(hspi);
        spi1_error_pending = 1;
    }
}
```

这是错误回调的另一种写法，应与工程已有的回调合并。主流程收到错误后，结合错误码判断是否需要中止、恢复外设或重试，并向本次请求的提交方报告失败。

如果传输在中途失败，设备可能已经接收了部分数据。重新发送整笔事务前，还需按通信协议恢复到可接受新事务的状态。

#### 8.7.2 超时机制（Timeout）

应用等待结果时可以设置期限，避免异常情况下永久等待。等待超时后，需要进一步确认 DMA 和外设是否仍在工作。

```text
等待超过本次传输的时间限制
    ↓
检查当前传输，必要时请求中止
    ↓
确认 DMA 停止访问缓冲区，完成外设与事务收尾
    ↓
处理旧通知，归还资源，再决定是否启动下一笔
```

**超时记录的是软件等待结果。** DMA 仍可能在访问缓冲区，所以应在确认中止或结束之后再释放、修改或复用该区域。

如果上一笔的通知迟到，新一笔又已经开始，程序可能把旧通知误认为新结果。可以在确认上一笔彻底收尾后清理旧事件，或用请求编号对应通知与当前请求。

#### 8.7.3 传输中止（Abort）

主动结束正在进行的传输时，需要协调 DMA 通道、外设 DMA 请求、事件标志和软件状态。SPI HAL 提供以下接口。

```c
HAL_StatusTypeDef status = HAL_SPI_Abort(&hspi1);
```

上面的阻塞式中止通过返回值报告调用结果。如果采用中止完成回调来推进应用流程，可以选择 `HAL_SPI_Abort_IT()`。

```c
HAL_StatusTypeDef status = HAL_SPI_Abort_IT(&hspi1);
```

应用通过 `HAL_SPI_AbortCpltCallback()` 处理中止完成事件。应在启动中止之前准备好接收事件，因为回调可能在中止调用过程中就发生。

```c
static volatile uint8_t spi1_abort_done = 0;

void HAL_SPI_AbortCpltCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        spi1_abort_done = 1;
    }
}
```

确认中止收尾时还应检查返回值和错误码，判断是否需要进一步恢复。通过 SPI HAL 启动的发送，优先使用 SPI 层的中止接口，由其协调 DMA 与 SPI。直接使用 DMA HAL 管理的传输，则有 `HAL_DMA_Abort()` 和 `HAL_DMA_Abort_IT()` 可用。 [SPI 中止接口实现](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_spi.c)

资源处理的顺序应保持清楚——先确认硬件停止使用缓冲区，再按协议结束事务，最后归还缓冲区和外设使用权。

## 九、DMA 与 FreeRTOS

第七、八章讲了如何启动异步传输、等待传输结果以及管理缓冲区和外设资源。第九至十一章沿着同一条执行链路，分别讨论多任务环境下的 DMA 使用、工程限制与故障排查。

第九章重点说明如何让 FreeRTOS 任务等待中断通知，以及多个任务共享外设时如何分配使用权。

在第八章中已经介绍，DMA 属于异步传输机制，应用程序需要通过同步机制协调传输前后的操作，通过互斥机制管理共享资源。

在 FreeRTOS 中，可以利用任务调度、信号量、任务通知和互斥锁等机制，实现 DMA 传输的管理。

### 9.1 DMA 与任务调度

DMA 启动后，由 DMA 控制器和外设负责数据传输，不需要 CPU 持续参与。因此，启动 DMA 的任务可以暂时进入阻塞状态，CPU 则可以调度其他就绪任务。

当 DMA 传输完成，并且 HAL 执行完必要的收尾操作后，可以在完成回调函数中通知等待传输结果的任务，使其重新进入就绪状态。

假设任务 A 需要等待 DMA 完成，且阻塞期间存在其他就绪任务。

![DMA 传输与 FreeRTOS 任务调度](../../Attachments/DMA-FreeRTOS-Task-Scheduling.svg)

任务进入 Blocked 状态并不会影响 DMA 的正常运行，因为 DMA 的数据搬运不依赖任务是否处于 Running 状态。

这种方式既能减少 CPU 参与数据搬运的次数，又能避免 CPU 持续轮询传输状态。

### 9.2 DMA 传输的同步机制

同步（Synchronization）用于协调不同执行主体之间的执行顺序。

对于 DMA，任务负责启动传输，而传输完成事件通常由中断处理程序负责处理。由于二者处于不同的执行上下文，因此需要建立事件通知机制，使任务能够获知传输结果。

FreeRTOS 中常用的同步机制如下：

| 内核对象 | 主要作用 | DMA 应用场景 |
| --- | --- | --- |
| 二进制信号量 | 传递事件信号 | 通知任务传输完成 |
| 任务通知 | 直接向指定任务传递通知 | 单个任务等待传输结果 |
| 队列 | 在不同执行主体间传递数据 | 传递传输结果、数据地址或请求 |
| 事件组 | 管理多个事件标志 | 等待多个外设完成传输 |

对于单个任务等待 DMA 完成的场景，通常使用二进制信号量或任务通知即可。

#### 9.2.1 同步机制的执行流程

以二进制信号量为例，任务启动 DMA 后尝试获取信号量。如果此时信号量不可用，任务进入阻塞状态；传输完成后，中断回调释放信号量，使等待该信号量的任务进入就绪状态。

![使用二进制信号量等待 DMA 完成](../../Attachments/DMA-FreeRTOS-Semaphore-Flow.svg)

如果 DMA 在任务调用 `xSemaphoreTake()` 之前就已经完成，信号量可以保存本次完成信号，此时任务能够直接获取信号量，而不必进入阻塞状态。

因此，信号量不仅能够唤醒阻塞任务，还能够保存尚未被任务获取的事件信号。

#### 9.2.2 同步机制的注意事项

使用同步机制时，需要保证同步信号与实际传输之间的对应关系。

- 启动 DMA 前，应确保同步对象已经创建，并且不存在上一次传输遗留的完成信号。
- DMA 成功启动后，才能等待本次传输的完成事件。
- 正常完成和异常结束均应具有相应的通知或处理机制。
- 等待传输结果时，应根据实际需求设置超时时间。
- 等待超时后，应确认 DMA 是否已经停止，不能直接将超时视为传输结束。

完成信号本身通常只表示某个事件已经发生。如果需要区分传输成功与失败，还需要记录相应的执行结果。

### 9.3 中断上下文与 FreeRTOS API

第六章已经介绍，HAL 回调函数虽然不是中断服务函数的入口，但如果由 ISR 间接调用，仍然处于中断上下文（Interrupt Context）。

因此，在 DMA 中断回调中调用 FreeRTOS API 时，应使用允许在中断上下文中执行的接口。

| 任务上下文 API | 中断上下文 API |
| --- | --- |
| `xSemaphoreGive()` | `xSemaphoreGiveFromISR()` |
| `xQueueSend()` | `xQueueSendFromISR()` |
| `xTaskNotifyGive()` | `vTaskNotifyGiveFromISR()` |
| `xEventGroupSetBits()` | `xEventGroupSetBitsFromISR()` |

事件组的 `xEventGroupSetBitsFromISR()` 会把置位请求交给 FreeRTOS 的定时器服务任务。它的返回值可用于检查请求是否成功入队。只需唤醒一个等待 DMA 的任务时，可以直接使用信号量或任务通知。 [FreeRTOS 事件组 API](https://www.freertos.org/Documentation/02-Kernel/04-API-references/12-Event-groups-or-flags/06-xEventGroupSetBitsFromISR)

#### 9.3.1 中断中的任务唤醒与任务切换

部分 `FromISR` 接口接收 `pxHigherPriorityTaskWoken` 输出参数。进入 ISR 后先初始化一个 `BaseType_t` 变量，再将它的地址传给接口。

```c
BaseType_t xHigherPriorityTaskWoken = pdFALSE;
```

该变量用于记录本次 API 调用是否使一个优先级高于当前运行任务的任务进入就绪状态。

将该变量传给下面的宏。值为 `pdTRUE` 时，宏会请求进行任务切换。

```c
portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
```

同一个 ISR 连续调用多个 `FromISR` 接口时，可以传入同一个变量，并在 ISR 结束前统一处理切换请求。

![DMA 中断通知任务并请求 PendSV 切换](../../Attachments/DMA-FreeRTOS-PendSV-Flow.svg)

`portYIELD_FROM_ISR()` 并不是在当前 DMA 回调中直接执行被唤醒的任务。在 Cortex-M FreeRTOS 移植中，需要进行任务切换时，会请求 PendSV 异常，由其完成上下文切换。

下面沿用前文的 SPI1 TX Normal 模式。通信任务独占 SPI1，并在启动传输前创建二进制信号量 `spi1_tx_done`。完成回调和错误回调通过同一个信号量唤醒该任务，任务取得信号量后再读取结果。

```c
static SemaphoreHandle_t spi1_tx_done;
static volatile HAL_StatusTypeDef spi1_tx_result;

static void SPI1_TxNotifyFromISR(HAL_StatusTypeDef result)
{
    BaseType_t xHigherPriorityTaskWoken = pdFALSE;

    spi1_tx_result = result;
    xSemaphoreGiveFromISR(spi1_tx_done, &xHigherPriorityTaskWoken);
    portYIELD_FROM_ISR(xHigherPriorityTaskWoken);
}

void HAL_SPI_TxCpltCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        SPI1_TxNotifyFromISR(HAL_OK);
    }
}

void HAL_SPI_ErrorCallback(SPI_HandleTypeDef *hspi)
{
    if (hspi->Instance == SPI1)
    {
        SPI1_TxNotifyFromISR(HAL_ERROR);
    }
}
```

示例中的 SPI1 专用于这条 DMA 发送路径，两个回调均通过中断路径执行。任务侧只在 `HAL_SPI_Transmit_DMA()` 返回 `HAL_OK` 后调用 `xSemaphoreTake()`。等待超时时，按第 8.7 节确认中止和收尾，再清理可能迟到的通知并开始下一笔。若工程已经定义同名 HAL 回调，应把通知逻辑合并到现有回调中。 [FreeRTOS Cortex-M3 移植](https://github.com/FreeRTOS/FreeRTOS-Kernel/blob/main/portable/GCC/ARM_CM3/portmacro.h) · [STM32F1 SPI HAL](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_spi.c)

#### 9.3.2 中断优先级限制

FreeRTOS 并不允许所有优先级的中断调用内核 API。

对于 STM32F103 使用的 Cortex-M3 内核，能够调用 `FromISR` API 的中断，必须满足 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 所规定的优先级限制。

例如，把 STM32F103 的 4 个优先级位全部用于抢占优先级，将允许调用内核 API 的最高逻辑中断优先级设为 5。

![抢占优先级为 0–15 时可调用 FromISR API 的范围示例](../../Attachments/DMA-FreeRTOS-IRQ-Priority.svg)

在图中的配置下，逻辑优先级 `0–4` 的中断紧迫性更高，不能调用 FreeRTOS 的 `FromISR` 接口。`5–15` 可以调用。常见配置中，`configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY` 写作 `5`，而内核使用的 `configMAX_SYSCALL_INTERRUPT_PRIORITY` 是左移后的寄存器编码，在 4 位优先级的 Cortex-M3 上为 `5U << 4`，即 `0x50`。

使用 `HAL_NVIC_SetPriority()` 时传入逻辑优先级 `5`。如果沿用第 5.1 节示例中的优先级 `1`，则需按当前 `FreeRTOSConfig.h` 调整。凡是可能进入上述回调并调用 FreeRTOS 的 IRQ 都要满足这条限制，包括 DMA IRQ 和 SPI 错误 IRQ。 [FreeRTOS Cortex-M 中断优先级说明](https://www.freertos.org/Documentation/02-Kernel/03-Supported-devices/04-Demos/ARM-Cortex/RTOS-Cortex-M3-M4)

因此，DMA 中断回调中如果使用了 FreeRTOS API，就必须同时保证 API 类型和 NVIC 中断优先级配置正确。

### 9.4 DMA 传输中的互斥与同步

互斥（Mutual Exclusion）用于限制多个任务对共享资源的访问，同步用于协调任务与事件之间的执行顺序。

当多个任务共享同一个通信外设时，通常需要同时使用这两种机制。

| 机制 | 主要职责 | 常用内核对象 |
| --- | --- | --- |
| 互斥 | 管理外设资源的使用权 | 互斥锁 |
| 同步 | 等待 DMA 传输结果 | 二进制信号量、任务通知 |

完整的资源访问流程如下：

![通过互斥锁保护完整的 DMA 通信事务](../../Attachments/DMA-FreeRTOS-Mutex-Lifetime.svg)

任务在等待 DMA 完成而进入阻塞状态时，仍然可以持有互斥锁。其他任务能够正常运行，但不能获取该互斥锁所保护的外设资源。

需要注意，FreeRTOS 的互斥锁具有所有权，应由获取互斥锁的任务负责释放，不能在 DMA 中断回调中释放互斥锁。

### 9.5 DMA 传输的任务化管理

对于多个任务频繁使用同一个外设的情况，可以建立独立的通信任务，由该任务统一管理传输请求、DMA 启动、完成事件及异常处理。

![多个业务任务通过队列向通信任务提交 DMA 请求](../../Attachments/DMA-FreeRTOS-Communication-Task.svg)

业务任务只负责提交传输请求，不直接操作底层外设。如果所有访问均由通信任务统一完成，就可以从软件架构上避免多个任务直接竞争同一个外设。

在这个生产者—消费者模型中，业务任务负责提交请求，通信任务从队列中取出请求并按顺序执行。队列按值复制请求结构体。如果结构体里存的是数据指针，队列只复制指针，生产者仍需保证所指的缓冲区在通信任务处理完之前有效。

## 十、DMA 的工程使用限制与注意事项

DMA 虽然能够减少 CPU 的数据搬运工作，但由于其具有独立访问内存、异步执行以及自动循环传输等特性，使用时仍需考虑内存安全、传输数量、数据一致性和资源开销等问题。

### 10.1 DMA 缓冲区的生命周期

缓冲区（Buffer）是用于临时存储待发送数据或已接收数据的一段内存区域。

由于 DMA 传输采用异步执行方式，启动函数返回后，DMA 仍然可能访问缓冲区。因此，缓冲区的生命周期必须覆盖 DMA 对其进行访问的整个过程。

不同存储方式具有不同的生命周期。

| 存储方式 | 生命周期 | 使用条件 |
| --- | --- | --- |
| 自动存储期的局部变量 | 执行所在代码块期间 | 离开代码块前必须结束 DMA 对其的访问 |
| 静态局部变量 | 程序运行期间 | 防止传输期间被修改 |
| 全局变量 | 程序运行期间 | 防止其他程序模块干扰 |
| 动态分配内存 | 分配至释放期间 | DMA 访问结束前不得释放 |

普通局部变量可以作为 DMA 缓冲区，前提是变量一直有效到 DMA 完成对它的访问。

此外，内存地址有效并不代表数据内容有效。即使使用全局变量或静态变量，也需要避免 DMA 传输期间的数据读写冲突。

例如，下面的函数把栈上的 `tx` 交给 SPI DMA 后立即返回。一旦 `HAL_SPI_Transmit_DMA()` 返回 `HAL_OK`，DMA 仍可能访问这个已经失效的对象。

```c
void SendCommand(void)
{
    uint8_t tx[] = {0xA5, 0x01};
    HAL_SPI_Transmit_DMA(&hspi1, tx, sizeof tx);  // 错误示例
}
```

如果函数内部会等待本次传输结束，并且超时路径也确认 DMA 已停止访问，局部数组可以覆盖 DMA 的访问期。如果函数需要立即返回，可以由调用方或通信任务持有发送缓冲区，直到收到本次传输结果。

### 10.2 DMA 缓冲区的数据一致性

第八章介绍了缓冲区所有权，即通过软件约定管理 CPU 与 DMA 对缓冲区的访问权限，避免双方同时操作同一数据区域。

#### 10.2.1 发送缓冲区

在 Memory to Peripheral 模式下，DMA 从内存读取数据并写入外设。

如果 CPU 在传输期间修改尚未被 DMA 读取的数据，最终发送的内容可能与启动传输时的数据不一致。

#### 10.2.2 接收缓冲区

在 Peripheral to Memory 模式下，DMA 从外设读取数据并写入内存。

如果 CPU 在 DMA 写入完成之前读取整个缓冲区，可能同时获得本次传输的新数据和上一次传输的旧数据。

****发送缓冲区****

![发送时 DMA 已读取和尚未读取的区域](../../Attachments/DMA-Buffer-Tx-Regions.svg)

****接收缓冲区****

![接收时 DMA 已写入和尚未更新的区域](../../Attachments/DMA-Buffer-Rx-Regions.svg)

因此，发送缓冲区主要需要保证数据内容的稳定性，接收缓冲区则需要保证读取时机的正确性。

对于具有 D-Cache 的处理器，还需要考虑 CPU 缓存与实际内存之间的一致性问题。STM32F103 不具有 D-Cache，因此暂时不涉及缓存清理（Clean）和缓存无效化（Invalidate）操作。

### 10.3 DMA 单次传输的数量限制

第四章已经介绍，STM32F103 的 `DMA_CNDTRx` 寄存器用于记录剩余传输数据项的数量。

计数寄存器的有效位宽为 16 bit，单次 DMA 传输最多可配置下面这个数量的数据项。

**Nₘₐₓ = 2¹⁶ − 1 = 65 535**

`CNDTR` 以数据项为单位计数。内存侧与外设侧宽度相同时，最大字节数等于最大数据项数乘以每项的字节数。

| 数据宽度 | 单个数据项大小 | 最大传输数量 | 最大数据量 |
| --- | --- | --- | --- |
| Byte（8 bit） | 1 Byte | 65535 | 65535 Bytes |
| Half Word（16 bit） | 2 Bytes | 65535 | 131070 Bytes |
| Word（32 bit） | 4 Bytes | 65535 | 262140 Bytes |

实际传输能够使用的数据宽度，还需要满足外设及 HAL 接口的要求。

当待传输的数据量超过 DMA 单次传输上限时，需要将数据拆分为多个数据块，并通过第八章介绍的同步等待、回调链式传输或任务调度等方式进行分段传输。

分段传输时，应同时管理数据地址、剩余传输数量以及整个通信事务的状态。

### 10.4 DMA 半完成事件与持续传输

DMA 使用 HT（Half Transfer）和 TC（Transfer Complete）两种正常传输进度事件。

HT 表示本轮传输达到一半，TC 表示本轮指定数量的数据已经搬运完成。把缓冲区长度设为偶数时，可以利用这两个事件划分等长的前、后半区，让 DMA 搬运和 CPU 处理并行进行。

#### 10.4.1 普通模式（Normal Mode）

以 DMA 接收为例，Normal 模式的 HT 事件产生后，CPU 可以开始处理已经写好的前半区，DMA 继续写入后半区。

当 TC 事件产生后，本轮 DMA 数据搬运结束，不再自动开启下一轮传输。

#### 10.4.2 循环模式（Circular Mode）

Circular 模式下，DMA 在完成一轮数据搬运后，会自动重新装载传输计数和内部地址位置，继续响应 DMA 请求。

因此，可以根据 HT 和 TC 事件，交替处理缓冲区的前半部分和后半部分。

**Circular 模式缓冲区**

![循环接收开始时 DMA 从前半区写入](../../Attachments/DMA-Circular-Rx-Initial-Phase.svg)

| 阶段 | DMA 的动作 | CPU 可处理的区域 |
| --- | --- | --- |
| 1. 启动传输 | DMA 从缓冲区起始位置开始写入数据。 | 等待前半区写满 |
| 2. 前半区写满（HT） | 继续写入后半区 | 处理本轮的前半区 |
| 3. 后半区写满（TC） | 本轮完成，计数重装并回到起始位置 | 处理本轮的后半区 |
| 4. 下一轮 | 重新写入前半区，随后继续写入后半区 | 前半区在 HT 时再次可读。上轮后半区必须在 DMA 回到该区前处理完 |

在 Circular 模式下，TC 仅表示当前轮次的数据搬运完成，而不表示整个 DMA 传输停止。因此，不能将 TC 事件直接作为释放整个缓冲区的依据。

以 8 项接收缓冲区为例，`HT` 对应 `rx[0]` 至 `rx[3]` 已写好，`TC` 对应 `rx[4]` 至 `rx[7]` 已写好。`TC` 过后，DMA 会从 `rx[0]` 开始覆盖前半区。若由任务处理数据，调度等待和实际处理的总时间都要计入可用时间。 [STM32F103 参考手册 RM0008，DMA 循环模式](https://www.st.com/resource/en/reference_manual/cd00171190-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf)

### 10.5 双缓冲机制（Double Buffering）

双缓冲的基本思想是使用两个缓冲区域，使数据搬运与数据处理能够同时进行。当一个缓冲区由 DMA 使用时，另一个缓冲区由 CPU 使用，随后交换两个缓冲区的职责。

这种交替使用缓冲区的方式也称为 Ping-Pong Buffer。

![双缓冲 A 和 B 交替交给 DMA 搬运与 CPU 处理](../../Attachments/DMA-Ping-Pong-Buffers.svg)

双缓冲可以降低 CPU 与 DMA 同时访问同一有效数据区域的风险，提高连续数据采集和处理的效率。

STM32F103 不具有部分高级 STM32 DMA 控制器提供的硬件双缓冲模式，但可以通过 Circular 模式配合 HT、TC 事件，将同一缓冲区划分为两个区域，实现类似的管理机制。

双缓冲不能从根本上解决数据处理速度不足的问题。如果 CPU 尚未处理完当前缓冲区，DMA 就再次向该区域写入数据，仍然会发生数据覆盖。因此，CPU 必须在 DMA 重新使用对应区域之前完成处理。

### 10.6 DMA 的性能开销与适用场景

DMA 能够减少 CPU 的数据搬运工作，但其使用过程本身也存在开销，包括传输参数配置、总线访问、通道仲裁、中断处理和状态管理等。

对于少量数据传输，配置和启动 DMA 所产生的开销可能超过直接传输的成本。对于大量数据或持续性数据传输，DMA 减少 CPU 介入的优势则更加明显。

| 应用场景 | 适合的传输方式 |
| --- | --- |
| 少量、低频数据收发 | 轮询 |
| 数据量较小且需要异步执行 | 中断 |
| 大批量连续数据传输 | DMA Normal |
| 连续采样或持续数据接收 | DMA Circular |
| 连续采集与并行数据处理 | DMA + 双缓冲机制 |

DMA 与 CPU 还可能同时访问片上总线，因此 DMA 并不是完全没有资源开销的数据传输方式。

**DMA 的主要价值是降低 CPU 占用率，而不一定是缩短外设的实际通信时间。**

## 十一、DMA 调试与故障排查

一次 DMA 传输涉及应用程序、HAL 驱动、DMA 控制器、通信外设以及中断系统等多个组成部分。

因此，DMA 故障应当按照传输的执行链路进行分层排查，通过确认各个阶段是否正常执行，逐步缩小故障范围。

### 11.1 DMA 的故障排查流程

按照正常执行链路进行分层排查，图中各阶段不代表严格的硬件时间顺序。

![按软件启动、DMA、外设、中断回调和应用层排查 DMA 故障](../../Attachments/DMA-Debug-Execution-Chain.svg)

排查过程中，应综合使用 HAL 返回值、句柄状态、硬件寄存器、中断执行情况和实际通信波形，而不是仅依据某一个状态判断整个传输是否正常。

### 11.2 软件启动阶段检查

首先检查 HAL 传输启动函数的返回值，以确认本次传输请求是否被驱动接受。

| 返回值 | 主要排查方向 |
| --- | --- |
| `HAL_OK` | 继续检查硬件传输过程 |
| `HAL_BUSY` | 上一次传输是否结束，资源是否被占用 |
| `HAL_ERROR` | 参数、初始化、DMA 启动及驱动错误 |
| `HAL_TIMEOUT` | 对应函数所等待的硬件条件是否满足 |

对于非阻塞式传输，`HAL_OK` 表示驱动接受了本次请求。硬件搬运和完成回调需要继续检查。

如果启动失败，应先处理启动阶段的问题，而不是直接检查传输完成回调。

返回值表适用于不同 HAL 接口。以 STM32F1 的 `HAL_SPI_Transmit_DMA()` 为例，启动函数走 `HAL_OK`、`HAL_BUSY` 或 `HAL_ERROR` 分支。在启动成功之后，应用仍可能等不到回调，或者驱动在收尾阶段报告错误。调试时先记函数返回值，再分别观察回调、`ErrorCode` 和应用等待的超时。 [STM32F1 SPI HAL](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_spi.c)

### 11.3 DMA 硬件传输阶段检查

确认传输成功启动后，应检查 DMA 控制器是否实际进行了数据搬运。

#### 11.3.1 DMA 配置检查

| 检查项目 | 检查内容 |
| --- | --- |
| DMA Clock | DMA 外设时钟是否开启 |
| Channel | DMA 通道映射是否正确 |
| EN | DMA 通道是否已使能 |
| DIR | 传输方向是否正确 |
| CPAR | 外设地址是否正确 |
| CMAR | 内存地址是否正确 |
| CNDTR | 初始传输数量是否正确 |
| PSIZE、MSIZE | 数据宽度是否正确 |
| PINC、MINC | 地址递增配置是否正确 |
| CIRC | 工作模式是否符合要求 |

#### 11.3.2 DMA Request 检查

第二章已经介绍，外设 DMA Request 是触发 DMA 数据搬运的硬件信号。

对于外设与内存之间的传输，仅使能 DMA 通道是不够的，还需要使能外设侧对应的 DMA 请求功能，并保证外设满足产生请求的条件。

例如：

| 外设 | 相关请求条件 |
| --- | --- |
| SPI TX | 发送缓冲区为空，且 TX DMA 请求已使能 |
| SPI RX | 接收缓冲区非空，且 RX DMA 请求已使能 |
| USART TX | 发送数据寄存器为空，且 TX DMA 请求已使能 |
| USART RX | 接收数据寄存器非空，且 RX DMA 请求已使能 |
| ADC | 满足相应转换完成条件，且 DMA 请求已使能 |

#### 11.3.3 DMA 传输进度检查

可以通过 CNDTR 的变化判断 DMA 数据搬运是否正在进行。

| CNDTR 表现 | 可能的原因或含义 |
| --- | --- |
| 始终保持初始值 | DMA 未启动、未收到请求或配置异常 |
| 持续递减 | DMA 正在搬运数据 |
| 递减后停在非零值 | 外设停止产生请求、DMA 被停止或发生异常 |
| 减为 0 | Normal 模式下本轮搬运结束 |
| 周期性递减并重新装载 | Circular 模式下持续进行传输 |

CNDTR 主要用于判断搬运进度，还需要结合 TCIF、TEIF 等标志判断传输结果。

沿用前文的 SPI1 TX、DMA1 Channel 3，可以在调试器中监视以下寄存器，或在同一处读取快照。这里先读取计数和标志，再按实际波形确认变化过程。

```c
uint32_t remaining = DMA1_Channel3->CNDTR;
uint32_t channel_config = DMA1_Channel3->CCR;
uint32_t dma_flags = DMA1->ISR;
uint32_t spi_request = SPI1->CR2;
```

`CNDTR` 始终保持初始值时，先检查 `CCR.EN` 和 `SPI_CR2.TXDMAEN`，再确认 SPI 是否已使能以及是否满足发送请求条件。若 Normal 模式下 `CNDTR` 已减到 `0`，接着判断 DMA 中断有没有处理、SPI 是否已经完成移位。 [STM32F103 参考手册 RM0008，DMA 与 SPI](https://www.st.com/resource/en/reference_manual/cd00171190-stm32f101xx-stm32f102xx-stm32f103xx-stm32f105xx-and-stm32f107xx-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf)

### 11.4 外设硬件状态检查

DMA 负责在内存与外设之间搬运数据，而真正的通信过程由外设硬件负责。

因此，DMA 正常完成数据搬运，并不代表外设已经完成通信。

| 外设 | 相关状态标志 | 检查内容 |
| --- | --- | --- |
| SPI | TXE、RXNE、BSY、OVR | 收发缓冲区、通信忙碌状态、溢出错误 |
| USART | TXE、TC、RXNE、ORE | 发送状态、接收状态、溢出错误 |
| ADC | EOC 等 | 转换是否正常完成 |
| DMA | HTIF、TCIF、TEIF | 搬运进度及错误状态 |

不同外设具有不同的通信完成条件，需要根据相应外设的硬件原理及 HAL 驱动实现进行判断。

例如 SPI 发送时，`TXE = 1` 表示发送缓冲区可接收下一项数据。最后一项已写入 `DR` 后，SPI 的移位过程仍可能在继续。结合第 6.3 节，应观察 `BSY` 和 `SCK` 波形，并按通信协议确认什么时候可以释放片选 `CS`。 [STM32F1 SPI HAL](https://github.com/STMicroelectronics/stm32f1xx-hal-driver/blob/master/Src/stm32f1xx_hal_spi.c)

### 11.5 DMA 中断与 HAL 回调检查

如果 DMA 已经完成数据搬运，但 HAL 状态没有恢复，或者用户回调函数没有执行，则需要检查中断及驱动收尾过程。

第六章已经介绍，中断处理过程可以划分为硬件中断请求、中断服务函数、HAL 中断处理、外设内部回调和用户回调五个环节。

1. **硬件中断请求**。检查 TCIF、TCIE 等标志及使能位。
2. **NVIC 与 ISR**。检查中断使能、优先级、屏蔽状态及中断入口。
3. **`HAL_DMA_IRQHandler()`**。检查 DMA 句柄、事件识别和标志清除。
4. **外设内部回调**。检查 DMA 回调关联及外设收尾条件。
5. **用户回调**。检查回调定义、注册及实际执行情况。

HAL 中断处理函数会清除已处理的标志。读取到 `TCIF = 0` 时，可以在中断入口处采样，或用回调计数判断完成事件是否已经处理。

同时，应结合 `hdma.State`、外设句柄的 `State` 和 `ErrorCode` 判断驱动是否正常完成收尾。

### 11.6 应用层问题检查

当 DMA 硬件、外设状态以及 HAL 回调均正常时，应进一步检查应用层的传输管理逻辑。

主要包括缓冲区生命周期、数据一致性、传输请求顺序、通信控制信号、任务同步与资源互斥等问题。

| 故障现象 | 优先排查方向 |
| --- | --- |
| 只有第一次传输成功 | HAL_BUSY、后续请求未重新提交 |
| 数据内容错误 | 数据宽度、地址递增、缓冲区内容 |
| 部分数据丢失 | 请求管理、传输数量、缓冲区覆盖 |
| 硬件完成但 HAL 一直 BUSY | DMA 中断、外设完成条件、HAL 收尾 |
| 回调正常但任务未恢复 | 同步对象、FromISR API、中断优先级 |
| 任务过早结束等待 | 残留完成信号、同步对象使用错误 |
| 通信波形正常但设备无响应 | 通信协议、控制信号及设备时序 |
| 多任务环境下偶发错误 | 外设资源竞争、缓冲区访问冲突 |

在确认硬件传输与软件管理状态时，可以结合以下调试工具。

| 调试工具 | 主要用途 |
| --- | --- |
| Keil Debug | 查看变量、寄存器、HAL 状态 |
| 断点 | 确认函数及回调是否执行 |
| 串口日志 | 记录传输结果、错误状态和执行流程 |
| 逻辑分析仪 | 分析通信数据及数字信号时序 |
| 示波器 | 检查波形质量、电平及时序 |

对于连续采样、高速通信等实时性较强的场景，应注意断点和日志输出可能改变原有的程序执行时序。

### 第九章至第十一章知识框架

| 章节 | 主要知识点 |
| --- | --- |
| 第九章 DMA 与 FreeRTOS | 任务阻塞与调度、信号量与任务通知、FromISR API、中断优先级限制、同步与互斥、独立通信任务 |
| 第十章 工程使用限制与注意事项 | 缓冲区生命周期、数据一致性、单次传输数量限制、HT 与 TC 事件、双缓冲机制、性能开销 |
| 第十一章 调试与故障排查 | 软件启动检查、DMA 配置检查、硬件请求与进度、外设通信状态、中断与回调、应用层逻辑 |

本文的 DMA 寄存器、通道和 HAL 示例以 STM32F103 为准。迁移到其他 STM32 系列时，应核对 DMA 的硬件结构、请求映射和对应系列的 HAL 实现。
