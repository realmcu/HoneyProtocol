:tocdepth: 2

0x18 手势命令
=============

.. container:: doc-status

   **第一版本**　捏一捏（double pinch）手势事件上报与状态查询。设备检测到一次捏一捏后主动推送 PINCH_EVENT；手机也可查询最近一次结果。

.. _cmd-18-section-1:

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
     - 18 00
     - ``18 00`` = Command 0x18，Version 0
   * - Key
     - 1B
     - 见规则
     - 事件上报与状态查询
   * - Length
     - 2B
     - —
     - Value 字节数（大端）
   * - Value
     - 可变
     - —
     - 见具体命令

多字节整数一律大端序。字段按字节对齐；Value 扩展字段只能追加在末尾，接收方遇到多出的字节直接忽略。

.. _cmd-18-section-2:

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
   * - ``0x01``
     - PINCH_EVENT
     - 设备 → 手机
     - 检测到一次“捏一捏”时主动推送
   * - ``0x02``
     - GET_STATE
     - 手机 → 设备
     - 查询最近一次捏一捏结果，Value 为空
   * - ``0x03``
     - STATE
     - 设备 → 手机
     - 返回最近一次捏一捏结果

1. PINCH_EVENT 与 STATE 的 Value 均为 3B：score 1B（最近一次触发窗口的概率百分比，0～100）+ count 2B（设备启动以来累计检测到的捏一捏事件数，Big-Endian，饱和 ``0xFFFF``）。
2. 设备检测到捏一捏后主动推送 Key ``0x01``；相邻两次事件至少间隔 1 秒（设备端去抖与冷却）。
3. 手机发送 Key ``0x02``（Value 空），设备回 Key ``0x03``，格式与 PINCH_EVENT 相同；尚未发生过捏一捏时 score 为 ``0x00``、count 为 ``0x0000``。
4. 事件推送需要 BLE 已连接；未连接时事件丢弃、不缓存补发（GET_STATE 的 count 仍然累计）。
5. 设备端识别：100 Hz、1 秒窗口（7 通道 IMU + PPG）连续滑窗推理，概率 ≥ 0.95 连续 3 个窗口（0.25 s 步长）触发一次，随后 1 秒冷却。
6. 设备收到未定义 Key 时忽略，不回应；版本号不是 0 时忽略。

.. _cmd-18-section-3:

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
   * - 0x01
     - PINCH_EVENT / 捏一捏事件
     - 设备 → 手机
     - ``18 00 01 00 03 64 00 01``
     - Value **3B**：score 1B（``0x64`` = 100%）+ count 2B（``0x0001`` = 第 1 次）
   * - 0x02
     - GET_STATE / 查询状态
     - 手机 → 设备
     - ``18 00 02 00 00``
     - Value **空**。请求设备返回最近一次捏一捏结果
   * - 0x03
     - STATE / 最近一次结果
     - 设备 → 手机
     - ``18 00 03 00 03 64 00 01``
     - Value **3B**：score 100%，count=1
   * - 0x03
     - STATE / 尚无事件
     - 设备 → 手机
     - ``18 00 03 00 03 00 00 00``
     - 示例：还没有检测到过捏一捏（score 0，count 0）
