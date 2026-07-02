================================================================================
                                样例使用说明
                             Sample Description
================================================================================
功能描述：
此样例演示了DAC的TIM触发功能，每隔1s，DAC的通道1输出数组中的数据。

Function descriptions:
This example demonstrates the TIM triggering function of DAC, channel 1 of DAC
outputs data from the array every 1 second.
================================================================================
测试环境：
测试用板：PY32F403_STK
MDK版本：5.28
IAR版本：9.20
GCC版本：GNU Arm Embedded Toolchain 10.3-2021.10

Test environment:
Test board: PY32F403_STK
MDK Version: 5.28
IAR Version: 9.20
GCC Version: GNU Arm Embedded Toolchain 10.3-2021.10

================================================================================
使用步骤：
1. 编译并下载程序；
2. PA4每隔1s输出0V,0.825V,1.65V,2.475V.3.3V；

Example execution steps:
1. Compile and download the program;
2. PA4 outputs 0V, 0.825V, 1.65V, 2.475V.3.3V every 1s
================================================================================
注意事项：
如果需要使用按键:
StartKit版本为V2.0以下,需将StartKit.h中的StartKitVersion 2 注释掉，并打开
StartKitVersion 1
StartKit版本为V2.0及以上版本,则无需操作
请注意部分型号不支持DAC，具体型号参考数据手册

Notes:
If you need to use buttons:
StartKit version is below V2.0, you need to comment StartKitVersion 2 in
StartKit.h, and open StartKitVersion 1 
StartKit version is V2.0 and above, no operation is required
Please note that some models do not support DAC. Please refer to the data manual 
for specific models

================================================================================
