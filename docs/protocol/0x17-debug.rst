:tocdepth: 2

0x17 调试命令
=============

.. container:: doc-status

   **第一版本**　调试数据查询；读取六轴传感器（重力加速度 + 角速度），每次返回 20 个连续采样点。

.. _cmd-17-section-1:

命令格式
--------

.. list-table:: L2 命令格式
   :header-rows: 1
   :widths: 18 10 18 54
   :class: protocol-table command-format columns-4

   * - 字段
     - 长度
     - 取值
     - 说明
   * - Header
     - 2B
     - 17 00
     - ``17 00`` = Command 0x17，Version 0
   * - Key
     - 1B
     - 见规则
     - 获取与返回
   * - Length
     - 2B
     - Value 字节数（大端）
     - Big-Endian
   * - Value
     - 可变
     - 见具体命令
     - 20 个六轴采样点

多字节整数一律大端序。字段按字节对齐；Value 扩展字段只能追加在末尾，接收方遇到多出的字节直接忽略。

.. _cmd-17-section-2:

规则
----

.. list-table:: Key 定义
   :header-rows: 1
   :widths: 12 30 16 42
   :class: protocol-table columns-4

   * - Key
     - 名称
     - 方向
     - 用途
   * - ``0x00``
     - GET_6AXIS
     - 手机 → 设备
     - 获取六轴数据（20 点），Value 为空
   * - ``0x01``
     - RETURN_6AXIS
     - 设备 → 手机
     - 返回 20 个六轴采样点

1. 手机发送 Key ``0x00``（Value 空），设备回 Key ``0x01``。本命令为单次查询，不建立订阅；手机按自己的节奏轮询。
2. 六轴数据为重力加速度 X/Y/Z + 角速度 X/Y/Z。
3. 每次返回设备最近 20 个连续采样点组成的窗口，按时间从旧到新排列（第 0 个最早，第 19 个最新），不提供更早的历史记录。
4. 返回 240B（20 × 12B）：每个采样点含重力加速度 X/Y/Z 各 2B + 角速度 X/Y/Z 各 2B。
5. 数值均为有符号 16 位、Big-Endian（二进制补码）。重力加速度为 512 LSB = 1 g（±4 g 量程换算值）；角速度为 8.75 mdps/LSB（±250 dps 量程）。
6. 设备未攒满 20 个有效采样点或传感器未就绪时不回应，手机按超时处理。
7. 设备收到未定义 Key 时忽略，不回应；版本号不是 0 时忽略。

.. list-table:: RETURN_6AXIS 数据字段
   :header-rows: 1
   :widths: 24 12 64

   * - 字段
     - 大小
     - 说明
   * - sample[n].accel_x
     - 2 bytes
     - 重力加速度，有符号 16 位，512 LSB = 1 g，Big-Endian
   * - sample[n].accel_y
     - 2 bytes
     - 重力加速度，有符号 16 位，512 LSB = 1 g，Big-Endian
   * - sample[n].accel_z
     - 2 bytes
     - 重力加速度，有符号 16 位，512 LSB = 1 g，Big-Endian
   * - sample[n].gyro_x
     - 2 bytes
     - 角速度，有符号 16 位，8.75 mdps/LSB，Big-Endian
   * - sample[n].gyro_y
     - 2 bytes
     - 角速度，有符号 16 位，8.75 mdps/LSB，Big-Endian
   * - sample[n].gyro_z
     - 2 bytes
     - 角速度，有符号 16 位，8.75 mdps/LSB，Big-Endian

每个采样点 12B，重复 20 次，共 240B；n = 0～19，按时间从旧到新。

.. _cmd-17-section-3:

具体命令
--------

.. list-table:: 协议数据示例
   :header-rows: 1
   :widths: 5 20 10 15 50
   :class: protocol-table command-detail columns-5

   * - Key
     - 名称 / 用途
     - 方向
     - 具体的命令
     - 数据说明
   * - 0x00
     - GET_6AXIS / 获取六轴数据
     - 手机 → 设备
     - ``17 00 00 00 00``
     - Value **空**。请求设备返回 20 个六轴采样点
   * - 0x01
     - RETURN_6AXIS / 20 个六轴样本
     - 设备 → 手机
     - ``17 00 01 00 F0`` + 240 B
     - Length = ``0xF0``\ （240B）：20 × 12B。首样本示例 ``00 00 00 00 02 00 00 00 00 00 00 00``\ （重力加速度 (0, 0, 1 g)，角速度 (0, 0, 0)）
