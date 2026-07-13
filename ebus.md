# EBUS功能描述

## EBUS模块框图
![alt text](企业微信截图_17769108116813.png)

### 事件输出方式
- 1. 同步模式：
- EBUS_DET_SEL = 00  : 外部信号--->事件输出（同步输出）
- EBUS_DET_SEL != 00 : 外部边沿信号--->Edge detect--->生成周期为系统时钟的单脉冲信号--->事件输出
- 2. 异步模式（透传）:外部信号--->事件输出（异步输出）
- 3. 常用同步输出模式（具有滤波效果）

### 事件延时
- 1. 同步模式：固定的两个系统时钟
- 2. 异步模式：取决于主从设备之间的线路延时

### 软件事件
- 1. 信号触发源：CPU
- 2. 设置CHX_SW_PUL位时---->一个系统时钟宽度的脉冲事件
- 3. 设置CHX_SW_LVL位时---->持续高电平事件
- 4. 软件事件不经过同步/异步选择器

### 通道事件输出从设备：GPIO
- 1. 方式一、PAD:选择带有EBUS输出复用的功能的GPIO（EVITx）
- ![alt text](企业微信截图_17773397577856.png)
```c
    /*主设备配置*/
    DDL_CMP_Output_Mode_Select(ACMP3, 0, 1);	//COMP3配置为EBUS同步输出(主设备为比较器3，例子)
    /*从设备配置*/
	DDL_GPIO_Config2AltFunc(GPIOA, GPIO_PIN_0, GPIOA0_AF6_EVT14);		//复用PA0为EBUS输出
    /*EBUS配置*/
	DDL_EBUS_Instance_Active();	//打开EBUS功能
	DDL_EBUS_StructInit(&eBusStruct);
    eBusStruct.syncMode     = EBUS_CHN_SYNC_MODE;   //同步模式
	eBusStruct.detSrc       = EBUS_CHN_DETSRC_SYNC;
    eBusStruct.mstrSrc      = (91U<< EBUS_CHN_SRCSEL_Pos); //输入源配置为比较器COMP3输出（举例）
    eBusStruct.channel      = EBUS_CHN_14;	//GPIOA0_AF6_EVT14 --- EBUS通道14
	eBusStruct.out2Pad  = EBUS_CHN_OUT2PAD_ENABLE;   //打开PAD功能
	DDL_EBUS_Init(EBUS, &eBusStruct);
```
- 2. 方式二、EBUS通道触发GPIO翻转功能
- 注意：1.每组IO同一时刻只能选择1个引脚作为EBUS的操作目标; 2.只支持EBUS通道0-7（任选）
- ![alt text](企业微信截图_17773400827422.png)
- ![alt text](企业微信截图_17773401703921.png)

```c
    /*主设备配置*/
    DDL_CMP_Output_Mode_Select(ACMP3, 0, 1);	//COMP3配置为EBUS同步输出(主设备为比较器3，例子)
    /*从设备配置*/
    DDL_GPIO_Config2Output(GPIOA, GPIO_PIN_0, 0, 0);
    memset(&gpioevt, 0, sizeof(GPIO_Evt_T));
    gpioevt.pin    = GPIO_PIN_0;
    gpioevt.evtChn = EBUS_CHN_0;
    gpioevt.evtAck = EVTACK_OP_TOGGLE;
    DDL_GPIO_EBus_Start(GPIOA, &gpioevt);   //配置GPIO事件控制寄存器
    /*EBUS配置*/
	  DDL_EBUS_Instance_Active();	    //打开EBUS功能
    DDL_EBUS_StructInit(&eBusStruct);
    eBusStruct.syncMode     = EBUS_CHN_SYNC_MODE;
    eBusStruct.detSrc       = EBUS_CHN_DETSRC_SYNC;
    eBusStruct.mstrSrc      = (91U<< EBUS_CHN_SRCSEL_Pos); //输入源配置为比较器COMP3输出（举例）
    eBusStruct.channel      = EBUS_CHN_0;   //以EBUS通道0为例
    DDL_EBUS_Init(EBUS, &eBusStruct);
```
- 3. 实测同一组GPIO，同一事件输入源（比较器），两个不同的pin可以选择不同的通道完成GPIO翻转输出和PAD输出
- 4. GPIO翻转输出具有滤波作用，PAD输出为比较器同步输出波形（没有滤波作用）
```c
int main(void)
{
  Ebus_TrigGpioToggle_Init();
  Ebus_Out2Pad_Init();
}

void Ebus_TrigGpioToggle_Init(void)
{
  //EBUS通道配置
  DDL_EBUS_Instance_Active();
  DDL_EBUS_StructInit(&eBusStruct);
  eBusStruct.detSrc       = EBUS_CHN_DETSRC_SYNC;
  eBusStruct.syncMode     = EBUS_CHN_SYNC_MODE;
  eBusStruct.mstrSrc      = (90U << 7);
  eBusStruct.channel      = EBUS_CHN_0;
	DDL_EBUS_Init(EBUS, &eBusStruct);

  //GPIO配置
  DDL_GPIO_Config2Output(GPIOA, GPIO_PIN_13, 0, 0);
	
	GPIO_Evt_T gpioevt;

	memset(&gpioevt,0,sizeof(GPIO_Evt_T));
	gpioevt.pin    = GPIO_PIN_13;
	gpioevt.evtChn = EBUS_CHN_0;
	gpioevt.evtAck = EVTACK_OP_TOGGLE;
	DDL_GPIO_EBus_Start(GPIOA, &gpioevt);
}


void Ebus_Out2Pad_Init(void)
{
  DDL_GPIO_Config2AltFunc(GPIOA, GPIO_PIN_0, GPIOA0_AF6_EVT14);
  DDL_EBUS_Instance_Active();
  /* rpfcEbus */
  DDL_EBUS_StructInit(&eBusStruct);
  eBusStruct.detSrc       = EBUS_CHN_DETSRC_SYNC;
  eBusStruct.out2Pad      = EBUS_CHN_OUT2PAD_ENABLE;
  eBusStruct.syncMode     = EBUS_CHN_SYNC_MODE;
  eBusStruct.mstrSrc      = (90U << 7); //master signal from TIMH_EVT_A
  eBusStruct.channel      = EBUS_CHN_14;
  DDL_EBUS_Init(EBUS, &eBusStruct);
}

```