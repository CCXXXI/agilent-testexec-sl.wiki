测试步骤：
1. 打开测试上位机软件（Test operation interface）
2. 选择加载测试序列（Load Test plan）
 
![image](https://user-images.githubusercontent.com/25550534/178393226-09768f6c-defd-4b60-85b8-35dcc2446ac8.png)

3. 扫描被测产品条形码
4. 将产品放置于测试夹具，按启动按钮启动测试
5. 测试完成后输出测试完成信号

上位机测试软件需求
1. 自动登录，去掉操作界面Login 、Exit按键去掉Bar Code
2. 扫码，设置光标问题
3. 程序界面增加圆形或者方形指示灯2个（分别命名sys、fix，初始状态红色，可显示绿色和红色两种颜色）
4. 自动启动测试（通信程序可靠性）
   1. 创建TCP Click，连接IP = 192.168.1.232:10000，连接成功，sys = 绿色，next step
连接失败，sys = 红色，定时5s尝试重新连接
   2. 设置光标，扫码
   3. 向server发送FE 02 00 00 00 08 6D C3查询DIO状态；
Server返回数据FE 02 01 01 50 5C ；
返回数据第四字节为DIO状态，判断DIO=0x01?  是则，fix变绿色，继续下一步，否则继续周期性执行本步骤定时500ms；

![image](https://user-images.githubusercontent.com/25550534/178393305-3d8d07b5-7ad3-4eaf-a23f-2769f281692f.png)

  4. 运行测试序列，等待测试完成
  5. 测试完成，向server发送FE 05 00 00 FF 00 98 35 
Server返回数据FE 05 00 00 FF 00 98 35,检查正确则fix变红色，错误fix变黄色，清除条码信息
  6. 重复执行4.2



