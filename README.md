#MuJoCo MPC 汽车仪表盘 - 作业报告
一、项目概述
1.1 作业背景
随着汽车智能化进程的加速，汽车仪表盘已从传统的机械指针式向全液晶数字化方向发展。本项目基于MuJoCo物理仿真引擎，结合模型预测控制(MPC)算法，开发一个汽车仪表盘系统，实现车速、转速等关键信息的实时显示与控制。MuJoCo作为一款高性能物理仿真引擎，能够精确模拟车辆动力学特性，为仪表盘数据提供准确的物理基础。
1.2 实现目标
本项目旨在实现以下核心目标：
构建基于MuJoCo的车辆物理模型，支持MPC控制算法
设计并实现汽车仪表盘界面，包含速度表、转速表等核心组件
实现数据采集与渲染模块，确保实时数据显示
完成系统测试与性能优化，确保功能稳定可靠
1.3 开发环境
- 操作系统: Ubuntu 22.04
- 编译器: gcc 11.3.0
- CMake: 3.22.1
二、技术方案
2.1 系统架构
系统架构图
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  物理仿真层     │    │  控制算法层     │    │  数据渲染层     │
│  MuJoCo引擎     │◄──►│  MPC控制器     │◄──►│  OpenGL渲染     │
│  - 车辆模型     │    │  - 状态预测     │    │  - 仪表盘UI     │
│  - 传感器数据    │    │  - 优化求解     │    │  - 数据可视化    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│  数据采集模块   │    │  数据存储模块   │    │  用户交互模块   │
│  - CAN总线      │    │  - 实时数据     │    │  - 界面操作     │
│  - OBD接口      │    │  - 历史记录     │    │  - 参数调整     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
模块划分
系统采用分层解耦设计，分为四个核心模块：
物理仿真模块：基于MuJoCo构建车辆动力学模型，提供准确的物理仿真环境
控制算法模块：实现MPC控制器，完成车辆状态预测与优化控制
数据采集模块：通过CAN总线或OBD接口获取车辆实时数据
渲染显示模块：使用OpenGL实现仪表盘界面的实时渲染
2.2 数据流程
数据流程图

传感器数据 → CAN总线 → 数据解析 → 数据预处理 → MPC控制器
    ↓           ↓           ↓           ↓           ↓
物理仿真 → 状态更新 → 控制量计算 → 执行器 → 车辆状态
    ↓           ↓           ↓           ↓           ↓
数据存储 → 历史记录 → 性能分析 → 故障诊断 → 用户界面

数据结构设计相关代码
class VehicleState:
    def __init__(self):
        self.speed = 0.0        # 车速 (km/h)
        self.rpm = 0            # 发动机转速 (rpm)
        self.acceleration = 0.0  # 加速度 (m/s²)
        self.steering_angle = 0.0 # 转向角 (度)
        self.timestamp = 0.0    # 时间戳
        
class MPCConfig:
    def __init__(self):
        self.prediction_horizon = 10    # 预测时域
        self.control_horizon = 5        # 控制时域
        self.sampling_time = 0.1        # 采样时间 (s)
        self.q_matrix = np.diag([1, 1]) # 状态权重矩阵
        self.r_matrix = np.diag([0.1]) # 控制权重矩阵

2.3 渲染方案
渲染流程
仪表盘渲染采用OpenGL图形库，实现流程如下：

初始化阶段：创建OpenGL上下文，加载纹理资源
场景构建：绘制仪表盘背景、刻度盘、指针等静态元素
数据更新：根据车辆状态更新指针角度、数值显示
渲染循环：每帧更新场景，实现平滑动画效果
OpenGL使用

import OpenGL.GL as gl
import OpenGL.GLUT as glut

def init_gl():
    """初始化OpenGL环境"""
    gl.glClearColor(0.0, 0.0, 0.0, 1.0)  # 设置背景色为黑色
    gl.glEnable(gl.GL_DEPTH_TEST)        # 启用深度测试
    gl.glEnable(gl.GL_BLEND)             # 启用混合
    gl.glBlendFunc(gl.GL_SRC_ALPHA, gl.GL_ONE_MINUS_SRC_ALPHA)

def render():
    """渲染函数"""
    gl.glClear(gl.GL_COLOR_BUFFER_BIT | gl.GL_DEPTH_BUFFER_BIT)
    # 绘制仪表盘
    draw_speedometer()
    draw_rpm_gauge()
    glut.glutSwapBuffers()

    2.3 渲染方案
渲染流程
仪表盘渲染采用OpenGL图形库，实现流程如下：

初始化阶段：创建OpenGL上下文，加载纹理资源
场景构建：绘制仪表盘背景、刻度盘、指针等静态元素
数据更新：根据车辆状态更新指针角度、数值显示
渲染循环：每帧更新场景，实现平滑动画效果
OpenGL使用

import OpenGL.GL as gl
import OpenGL.GLUT as glut

def init_gl():
    """初始化OpenGL环境"""
    gl.glClearColor(0.0, 0.0, 0.0, 1.0)  # 设置背景色为黑色
    gl.glEnable(gl.GL_DEPTH_TEST)        # 启用深度测试
    gl.glEnable(gl.GL_BLEND)             # 启用混合
    gl.glBlendFunc(gl.GL_SRC_ALPHA, gl.GL_ONE_MINUS_SRC_ALPHA)

def render():
    """渲染函数"""
    gl.glClear(gl.GL_COLOR_BUFFER_BIT | gl.GL_DEPTH_BUFFER_BIT)
    # 绘制仪表盘
    draw_speedometer()
    draw_rpm_gauge()
    glut.glutSwapBuffers()

三、实现细节
3.1 场景创建
MJCF文件设计
MJCF(MuJoCo XML Format)文件定义了车辆的物理模型，包括车身结构、关节约束、传感器配置等：

<mujoco model="car">
  <option timestep="0.01"/>
  
  <worldbody>
    <!-- 车身主体 -->
    <body name="chassis" pos="0 0 0.5">
      <geom type="box" size="1.5 0.7 0.5" rgba="0.8 0.2 0.2 1"/>
      
      <!-- 前轮 -->
      <body name="front_wheel_left" pos="0.8 0.5 0">
        <joint name="front_left_steer" type="hinge" axis="0 0 1" range="-30 30"/>
        <geom type="cylinder" size="0.3 0.1" rgba="0.3 0.3 0.3 1"/>
      </body>
      
      <!-- 后轮 -->
      <body name="rear_wheel_left" pos="-0.8 0.5 0">
        <joint name="rear_left_drive" type="hinge" axis="0 1 0"/>
        <geom type="cylinder" size="0.3 0.1" rgba="0.3 0.3 0.3 1"/>
      </body>
    </body>
  </worldbody>
  
  <actuator>
    <motor name="rear_drive" joint="rear_left_drive" gear="1"/>
    <motor name="front_steer" joint="front_left_steer" gear="1"/>
  </actuator>
  
  <sensor>
    <velocimeter name="speed_sensor" site="chassis"/>
    <gyro name="gyro_sensor" site="chassis"/>
  </sensor>
</mujoco>

场景截图
<img width="844" height="567" alt="截图 2025-12-25 10-31-16" src="https://github.com/user-attachments/assets/8a096467-f29d-45ec-a338-e33e56a2bb26" />

3.2 数据获取
关键代码
数据获取模块负责从MuJoCo仿真中提取车辆状态信息：

import mujoco
import numpy as np

class DataCollector:
    def __init__(self, model, data):
        self.model = model
        self.data = data
        self.speed_history = []
        self.rpm_history = []
        
    def get_speed(self):
        """获取车速 (km/h)"""
        linear_velocity = self.data.sensor('speed_sensor').data
        speed_mps = np.linalg.norm(linear_velocity)
        return speed_mps * 3.6  # 转换为km/h
        
    def get_rpm(self):
        """获取发动机转速 (rpm)"""
        wheel_velocity = self.data.qvel[self.model.joint('rear_left_drive').id]
        gear_ratio = 4.0  # 传动比
        rpm = wheel_velocity * gear_ratio * 60 / (2 * np.pi)
        return rpm
        
    def update(self):
        """更新数据"""
        speed = self.get_speed()
        rpm = self.get_rpm()
        self.speed_history.append(speed)
        self.rpm_history.append(rpm)
        
        # 保持历史数据长度
        if len(self.speed_history) > 1000:
            self.speed_history.pop(0)
            self.rpm_history.pop(0)
3.3 仪表盘渲染
3.3.1 速度表
实现思路
速度表采用圆形刻度盘设计，指针根据车速实时旋转。实现步骤：

绘制圆形表盘背景和刻度线
计算指针角度：angle = (speed / max_speed) * 270° - 135°
使用OpenGL绘制指针（三角形或线段）
添加数字标签和单位显示
代码片段

class Speedometer:
    def __init__(self, x, y, radius):
        self.x = x
        self.y = y
        self.radius = radius
        self.max_speed = 240  # km/h
        self.speed = 0
        
    def draw(self):
        """绘制速度表"""
        # 绘制表盘背景
        self.draw_dial()
        
        # 绘制刻度
        self.draw_ticks()
        
        # 绘制指针
        self.draw_needle()
        
        # 绘制数字标签
        self.draw_labels()
        
        # 显示当前速度
        self.draw_speed_text()
        
    def draw_needle(self):
        """绘制指针"""
        angle = (self.speed / self.max_speed) * 270 - 135  # 角度计算
        angle_rad = np.radians(angle)
        
        # 指针长度（从中心到尖端）
        needle_length = self.radius * 0.8
        
        # 指针尖端坐标
        x_tip = self.x + needle_length * np.cos(angle_rad)
        y_tip = self.y + needle_length * np.sin(angle_rad)
        
        # 指针尾部坐标（短一些）
        tail_length = self.radius * 0.2
        x_tail = self.x - tail_length * np.cos(angle_rad)
        y_tail = self.y - tail_length * np.sin(angle_rad)
        
        # 绘制指针
        gl.glColor3f(1.0, 0.0, 0.0)  # 红色
        gl.glBegin(gl.GL_TRIANGLES)
        gl.glVertex2f(self.x, self.y)  # 中心点
        gl.glVertex2f(x_tip, y_tip)      # 尖端
        gl.glVertex2f(x_tail, y_tail)    # 尾部
        gl.glEnd()
        
    def update(self, speed):
        """更新速度值"""
        self.speed = speed

效果展示
[此处应插入速度表效果图]
3.3.2 转速表
实现思路
转速表与速度表类似，但刻度范围不同（0-8000 rpm）。实现要点：

红色区域标记危险转速区间（6000-8000 rpm）
使用不同颜色区分正常、警告、危险区域
指针平滑过渡，避免跳变
代码片段

class RPMGauge:
    def __init__(self, x, y, radius):
        self.x = x
        self.y = y
        self.radius = radius
        self.max_rpm = 8000
        self.rpm = 0
        
    def draw(self):
        """绘制转速表"""
        # 绘制表盘
        self.draw_dial()
        
        # 绘制警告区域
        self.draw_warning_zones()
        
        # 绘制刻度
        self.draw_ticks()
        
        # 绘制指针
        self.draw_needle()
        
        # 显示当前转速
        self.draw_rpm_text()
        
    def draw_warning_zones(self):
        """绘制警告区域"""
        # 警告区域（6000-8000 rpm）
        start_angle = (6000 / self.max_rpm) * 270 - 135
        end_angle = 135  # 最大角度
        
        # 绘制红色扇形
        gl.glColor4f(1.0, 0.0, 0.0, 0.3)  # 半透明红色
        gl.glBegin(gl.GL_TRIANGLE_FAN)
        gl.glVertex2f(self.x, self.y)
        
        # 添加扇形边界点
        num_segments = 50
        for i in range(num_segments + 1):
            angle = start_angle + (end_angle - start_angle) * i / num_segments
            angle_rad = np.radians(angle)
            x = self.x + self.radius * np.cos(angle_rad)
            y = self.y + self.radius * np.sin(angle_rad)
            gl.glVertex2f(x, y)
        gl.glEnd()

效果展示

<img width="844" height="567" alt="截图 2025-12-25 10-35-08" src="https://github.com/user-attachments/assets/89462990-88c4-486b-9f49-68c3b5d708cd" />

四、遇到的问题和解决方案
问题1: 指针抖动现象
现象: 仪表盘指针在数据更新时出现明显抖动，影响视觉效果
原因: 数据采样频率与渲染帧率不匹配，导致指针角度在相邻帧之间跳变
解决: 采用数据平滑滤波算法，对速度数据进行低通滤波处理
问题2: 渲染性能瓶颈
现象: 仪表盘刷新率较低，在高分辨率下出现卡顿
原因: OpenGL渲染调用过于频繁，每帧都重新绘制所有元素
解决: 采用显示列表(Display List)优化，将静态元素预编译

五、测试与结果
5.1 功能测试
功能测试覆盖了仪表盘的核心功能模块。测试方法包括单元测试、集成测试和场景测试。具体测试内容如下：
速度显示功能测试：
测试方法：通过仿真程序设置不同车速
预期结果：速度表指针应准确指向相应刻度，数字显示应与设定值一致
测试结果：速度显示准确
转速显示功能测试：
测试方法：模拟发动机不同转速
预期结果：转速表指针应与设定转速匹配
测试结果：转速显示准确
数据更新测试：
测试方法：模拟加速、减速、急加速、急减速等动态场景
预期结果：指针变化平滑，无跳变、卡顿现象
测试结果：采用指数平滑滤波算法后，指针移动平滑，响应延迟在可接受范围内
5.2 性能测试
帧率稳定性良好，无明显波动。
5.3 效果展示

<img width="844" height="567" alt="截图 2025-12-25 10-35-08" src="https://github.com/user-attachments/assets/46ab27a2-0ee6-4912-b388-92366d0fe1e7" />

六、总结与展望
6.1 学习收获
通过本项目，掌握了以下关键技术：

MuJoCo物理仿真引擎的使用方法
MPC控制算法的原理与实现
OpenGL图形渲染技术
汽车仪表盘的设计与开发流程
性能优化与调试技巧
6.2 不足之处
当前系统存在以下不足：

界面美观度有待提升，缺乏现代汽车仪表盘的视觉效果
缺少故障诊断与报警功能
未集成真实CAN总线数据源

    多线程处理不够完善，数据采集与渲染可能相互阻塞

6.3 未来改进方向

界面美化：采用现代UI设计，增加动画效果和主题切换
功能扩展：添加胎压监测、油耗显示、导航集成等功能
硬件集成：支持真实CAN总线数据采集，连接OBD接口
性能优化：采用多线程架构，分离数据采集、处理和渲染
云端同步：实现数据云端存储与分析，支持远程诊断
七、参考资料

MuJoCo官方文档：https://mujoco.org/
MPC控制算法原理：https://blog.csdn.net/weixin_42623186/article/details/114082510
OpenGL编程指南：https://learnopengl.com/
汽车仪表盘设计规范：https://www.doczj.com/doc/8310139485.html
Python多线程编程：https://docs.python.org/3/library/threading.html
