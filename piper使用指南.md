# Piper使用指南

> 20261122

## 启动事项

1. 重启go记得关闭夹爪！**一般上电之后执行一次恢复+回零即可开始操作**。恢复时，查看传感器示数是否正常，例如J6变为360度，以及在调零姿态下明显偏离0的项。若机械臂突然down, 不要up, 而是重新插拔can再up, 通过watch查看是否恢复收帧。

2. 在插拔can线后在go上位机

   ```bash
   ssh unitree-go
   sudo ip link set can0 type can bitrate 1000000 && sudo ip link set can0 up
   # 输出RTNETLINK answers: Device or resource busy或无输出
   ```

   成功后检查：

   ```
   ip -details link show can0
   ```

   预期包含 UP、bitrate 1000000、ERROR-ACTIVE


3. 机械臂使能，失能，读取角度：读取的是传感器示数角

```bash
cd /home/isee-pst/unitree_ros2/VLM_Nav
bash scripts/piper_arm_power.sh enable
bash scripts/piper_arm_power.sh disable
bash scripts/piper_arm_power.sh watch
```

1. **恢复**机械臂状态至可控制，恢复前状态是`READY + STANDBY` 且无占用。can线经常接触不良，要在拓展坞上按紧一点。

```bash
cd /home/isee-pst/unitree_ros2/VLM_Nav
bash scripts/piper_recover_can.sh

# 验证收帧
sudo ip link set can0 type can bitrate 1000000
sudo ip link set can0 up
timeout 5 candump -n 4 can0
```

4. 故障恢复：完成冷却、解除接触和清障后，清除碰撞或限位导致的错误。

```bash
# 全部恢复
cd /home/isee-pst/unitree_ros2/VLM_Nav
bash scripts/piper_recover_can.sh --recover
```

最终显示 `state=READY`、`ctrl_mode=1` 且退出码为 0，即表示恢复成功

5. WAIT_ARM_OWNER表示有进程占用机械臂。使用下面的脚本解除占用。

```bash
cd /home/isee-pst/unitree_ros2/VLM_Nav
bash scripts/piper_release_owners.sh
```

6. **回零**，若回零过程中遇到卡顿和机械卡壳响声，先怀疑是否**零位改变**：在调零姿势下读取关节角数据，若示数全零则无需重新调零；若有明显偏差，则需要重新调零。

```bash
ssh -t unitree-go 'cd ~/piper-vision-current && PIPER_VISION_GRASP_PYTHON="$HOME/piper-handeye-20261112/.handeye-venv/bin/python" bash scripts/piper_return_zero.sh'
```

### 静止抓取测试和放置

将go趴下，物块放在视野内，保证空旷且可见完整物块。

```bash
cd ~/unitree_ros2/VLM_Nav
# 底盘静止，仅抓一次
bash scripts/piper_grasp_once.sh "纸盒上方的红色方块"

bash ~/unitree_ros2/VLM_Nav/scripts/piper_place_once.sh
```

### 手眼标定

先将标定板用胶带固定在机械臂末端，检查是否可以用多个机械臂姿势仍可完全看到标定板。**默认**标定板的黑框边长<span style="color:red">100mm</span>. 然后运行

```bash
cd /home/isee-pst/unitree_ros2/VLM_Nav
/usr/bin/python3 scripts/piper_board_depth.py --marker-id 实际ArUco码ID

# 有一个字典不同的
cd /home/isee-pst/unitree_ros2/VLM_Nav
/usr/bin/python3 scripts/piper_board_depth.py --dictionary DICT_4X4_50 --marker-id 11
```

此时按照提示进行拍照，尽量收集多样且全面的机械臂姿势，换姿势都尝试旋转至少两个关节。

建议求解后，将标定的拟合可视化：使用相机深度点云叠加机械臂模型放入3D模型中，观察FK所得的夹爪位置（机械臂模型）是否与观测位置（深度点云的夹爪）位置重合。

注意！求解计算要补偿<span style="color:red">实际关节角与传感器示数的差值</span>！！！

### 回零脚本用法：（go上位机）

回零允许从非法的限位外状态回到限位内。但是不允许规划一条从限位内移动到限位外的路径。

关键： 因为实际关节角与传感器示数有差值， 所以这个限位内外都是实际关节角不是传感器值。

```bash
cd /home/unitree/piper-zero-20261119
export PIPER_VISION_GRASP_PYTHON=/home/unitree/piper-handeye-20261112/.handeye-venv/bin/python
bash scripts/piper_return_zero.sh --help
# 退出0且动作列表包含 `zero`然后执行回零
bash scripts/piper_return_zero.sh

# 或者直接使用下面一条命令
ssh -t unitree-go 'cd ~/piper-vision-current && PIPER_VISION_GRASP_PYTHON="$HOME/piper-handeye-20261112/.handeye-venv/bin/python" bash scripts/piper_return_zero.sh'
```

## 不要轻易开视教，否则需要重启go

### 使用SDK返回CAN模式：(退出视教返回给代码控制)

```python
手动切换时，先退出抓取等控制程序，然后在 Go2 终端中执行（目录不限）：

/home/unitree/piper-handeye-20261112/.handeye-venv/bin/python

进入 >>> 提示符后，先初始化连接：

import time
from piper_sdk import C_PiperInterface_V2

piper = C_PiperInterface_V2("can0")
piper.ConnectPort(can_init=True, piper_init=False, start_thread=True)
time.sleep(0.3)

# piper.MotionCtrl_1(grag_teach_ctrl=0x02)  # 结束记录，退出拖动示教
time.sleep(0.2)
piper.MotionCtrl_1(grag_teach_ctrl=0x00)
piper.MotionCtrl_2(1, 1, 20, 0)
# CAN控制、关节模式、20%速度

切换后检查：

time.sleep(0.3)
s = piper.GetArmStatus().arm_status
print(s.ctrl_mode, s.teach_status)  # 应为 1 0

操作完成后执行 
piper.DisconnectPort()
exit()

如果上面那个输出已经是1 0就不用执行下面的了
```

```bash
# 恢复收帧在go上位机
bash ~/.local/state/piper-vision-grasp/fit25-j56-live-tools/restore-can.sh
看到 can0 UP 并出现 2A1\#… 即表示恢复
```

## 机械臂调零（很关键，仔细阅读）

![piper回零后状态](figs/piper回零后状态.jpeg)

这个软件有问题，当摆好设零姿势后，在电机配置里面让全部关节 零点确认后得到的值与教程视频的值<span style="color:red">不同</span>， 导致此处回零不能得到预期的结果。因此**<span style="color:red">逐个</span>关节设置零点**，此时我们的机械臂<span style="color:blue">采集的数据</span>为全0，<span style="color:blue">调零姿势处</span>关节角值为[0.107,-1.956,2.219,0.000,19.422,0.000]。 由此，后续所有姿势的关节角**加上这行值**重新计算FK。

### <span style="color:red">实际关节角= 传感器值+[0.107,-1.956,2.219,0.000,19.422,0.000]</span>度

即
$$
实际关节角= 传感器值+[0.107,-1.956,2.219,0.000,19.422,0.000]
$$
回零建议回到机械臂实际零点，因为调零位姿很容易卡住。

- 下面是机械臂限位的范围参考。

| 关节 |   模型机械限位（约） |   有效机械角目标范围 |
| ---- | -------------------: | -------------------: |
| J1   | −150.000 ～ +150.000 | −149.893 ～ +150.000 |
| J2   |        0 ～ +179.909 |        0 ～ +178.044 |
| J3   |        −169.997 ～ 0 |        −167.781 ～ 0 |
| J4   |   −99.981 ～ +99.981 |   −99.981 ～ +99.981 |
| J5   |   −69.901 ～ +69.901 |   −50.578 ～ +69.900 |
| J6   | −120.000 ～ +120.000 | −120.000 ～ +120.000 |
