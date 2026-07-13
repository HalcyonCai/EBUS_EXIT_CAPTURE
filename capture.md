# KPM32输入捕获案例

## IO输入->EBUS->定时器TI1
- 1. 本案例通过EBUS模块将IO信号PA1透传输入至定时器TIMS2，使用同步模式，且关闭边沿检测
- ![alt text](企业微信截图_17791715755420.png)
- 2. EBUS配置代码如下：
```c
    DDL_EBUS_StructInit(&eBusStruct);
	eBusStruct.syncMode     = EBUS_CHN_SYNC_MODE;       //同步模式
	eBusStruct.mstrSrc      = EBUS_CHN_MSTR_IO1_SOURCE; //EBUS信号源-IO1
	eBusStruct.detSrc       = EBUS_CHN_DETSRC_SYNC;     //同步输入源直接输出，关闭边沿检测
	eBusStruct.channel      = EBUS_CHN_13;              //设置EBUS通道
	DDL_EBUS_Init(EBUS, &eBusStruct);
```
- 3. 如上EBUS配置我们选择同步输入源直接输出，关闭边沿检测；若开启边沿检测，则通道输出位系统时钟域的单周期脉冲事件；假设设置为上升沿检测EBUS_CHN_DETSRC_RISING，则当PA1输入信号有上升边沿时，EBUS会输出单脉冲信号，假设此时配置了定时器TIMS2的输入捕获滤波器，被进行滤波的信号为EBUS输出事件的单脉冲信号，由于周期极端，该信号会被滤波器滤除；因此若配置EBUS的边沿检测，则需关闭输入捕获滤波器
- ![alt text](企业微信截图_17791719722699.png)

## 定时器TIMS2配置
- 1. 预分频器配置
```c
    DDL_TIMS_Capture_StructInit(&tmrStruct);
	tmrStruct.prescaler = 4000-1;           // 分频系数设置为4000
	DDL_TIMS_Capture_Init(TIMS2,&tmrStruct);
```
- 2. 设置CC1P和CC1NP配置通道极性， 上升沿：CC1NP=CC1P=0; 下降沿：CC1NP=0;CC1P=1;双边沿：CC1NP==CC1P=1
- ![alt text](企业微信截图_17791734913963.png)
```c
    DDL_TIMS_Ch1_Capture_Polar_Config(TIMS2, 0, 0);     //设置上升沿触发
```
- 3. 选择通道映射TI0，输入滤波器配置
```c
	DDL_TIMS_Capture_Channel1_StructInit(&capStruct);
	capStruct.chxDirectSel = TIMS_IC1_DIRECTTI1;        //CC1通道配置为输入，IC1映射到TI1
	capStruct.chxFilterEventNum  = 1;                   //事件滤波器
	capStruct.chxFilter      = 3;                       //采样频率滤波,最大值为6,最大采样分辨率为32
	DDL_TIMS_Capture_Channel1_Config(TIMS2,&capStruct);
```
- 4. 从模式控制器配置为复位模式，检测到TRGI有效极性，TRGI的有效极性与外部输入所选的极性相关，选上升沿：上升沿触发复位；
选下降沿：下降沿触发复位；CNT计数器清0；开启后不管上升沿还是下降沿触发捕获中断，CCR1值读回都是周期值
- ![alt text](企业微信截图_17792602684135.png)
```c
    DDL_TIMS_SlaveMode_Config(TIMS2,TIMS_CLOCKSOURCE_TI1FPT,TIMS_SLAVEMODE_RESET);
```
- 5. 使能CC1捕获
```c
    DDL_TIMS_PWM_Enable(TIMS2,0x01);
```
- 6. TIMS输入复用控制寄存器，选择EBUS事件通道作为TI0输入
- ![alt text](企业微信截图_1779176553716.png)
```c
	MODIFY_REG(TIM_COMMON->TIMS_IMCR, (0xFF<<16), (0x1<<16));
	MODIFY_REG(TIM_COMMON->TIMS_IMCR, (0xFUL << 20), ((13 & 0xFUL) << 20));
```

- 7. 使能CC1输入捕获中断
```c
	NVIC_SetPriority(TIMS2_IRQn, 0);
	NVIC_EnableIRQ(TIMS2_IRQn);
	DDL_TIMS_IntEnable(TIMS2,TIMS_IER_CC1IE);
```

## 实验及波形分析
- 输入波形：参考exti.md文件中的PWM波形，充电和放电时间为150us
- 实验1: 不使用输入捕获滤波器，配置为上升沿或者下降沿极性触发，5V和3.3V供电
- 结果1: 3.3V供电时，预期结果与实际结果一致；5V供电时不管是上升沿和下降沿，进入捕获中断的时机不确定，如下图
- ![alt text](企业微信截图_17791581089603.png)
- 实验2: 输入捕获滤波器分辨率为 Fsampling = fDTS/4,配置为上升沿或者下降沿极性触发，5V和3.3V供电
- 结果2： 5V供电时且配置为上升沿触发时，不管是上升沿还是下降沿均进入输入捕获中断（与上一章外部中断结果一致）
- ![alt text](企业微信截图_17791593044814.png)
- 实验3：基于实验2将输入捕获滤波器分辨率设置最大为Fsampling = fDTS/32
- 结果3: 5V供电时，且配置为上升沿触发时，仅在上升沿进入输入捕获中断（解决充放电慢的PWM波形捕获错误问题）
- ![alt text](企业微信截图_17791760635990.png)
- 扩展实验4: 使用EBUS自带的IO上升沿边沿检测（此时不可以增加输入捕获滤波，单脉冲事件信号进入TI0）
- 结果4: 3.3V供电，仅在上升沿进入输入捕获中断;5V供电，进入捕获中断的时机不确定，如下图
- ![alt text](企业微信截图_17791781812184.png)