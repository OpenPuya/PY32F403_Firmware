================================================================================
                                样例使用说明
                                Sample Description
================================================================================
功能描述：
此样例演示了在TIM1中使用DMA连续两次burst传输数据的功能，burst每传输一次更新三
个寄存器，PSC,ARR,RCR，在更新事件中断中，LED会闪烁，通过逻辑分析仪监测，可看到
LED的翻转间隔会从第一次的2s，第二次2s，第三次1s,第四次及后续变为0.5s，此时两次
burst传输完成，并且PCS,ARR,RCR均更新完毕。

Function descriptions:
This sample demonstrates the function to transfer data in TIM1 using DMA in two 
consecutive bursts.burst updates three registers(PSC,ARR,RCR) per transfer.In 
the interruption of update event, LED will be blinked. Through the monitoring of
logic analyzer, it can be seen that the flipping interval of LED will change 
from 2s for the first time, 2s for the second time, 1s for the third time, and 
0.5s for the fourth and subsequent times. At this time, the two burst
transmission is completed, and PCS、ARR and RCR are all updated.
================================================================================
测试环境：
测试用板：PY32F403_STK
MDK版本： 5.28
IAR版本： 9.20
GCC版本：GNU Arm Embedded Toolchain 10.3-2021.10

Test environment:
Test board: PY32F403_STK
MDK Version: 5.28
IAR Version: 9.20
GCC Version: GNU Arm Embedded Toolchain 10.3-2021.10
================================================================================
使用步骤：
1. 下载并运行程序
2. 观察LED闪烁频率越来越快

Example execution steps:
1. compile and download the program to MCU and run it;
2. Observe the LED flashing frequency getting faster and faster
================================================================================
注意事项：
如果需要使用按键:
StartKit版本为V2.0以下,需将StartKit.h中的StartKitVersion 2 注释掉，并打开
StartKitVersion 1
StartKit版本为V2.0及以上版本,则无需操作

Notes:
If you need to use buttons:
StartKit version is below V2.0, you need to comment StartKitVersion 2 in
StartKit.h, and open StartKitVersion 1 
StartKit version is V2.0 and above, no operation is required

================================================================================