:tocdepth: 2

0x15 上帝权限命令
=================

.. container:: doc-status

   **草案**　特权调试通道，用于手机直接触发设备侧受限操作；当前只定义封包与 Key 分配，子命令细节待补充。

.. warning::

   特权命令。
   本命令绕过常规业务校验，可能改变设备配置、蓝牙地址等关键状态。手机端必须限制入口，设备端只应在调试或产测固件中启用。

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
     - 15 00
     - ``15 00`` = Command 0x15，Version 0
   * - Key
     - 1B
     - 见规则
     - 子命令编号
   * - Length
     - 2B
     - Value 字节数
     - Big-Endian
   * - Value
     - 可变
     - 见具体命令
     - 各 Key 独立定义

多字节整数均使用 Big-Endian。未定义的 Key 保留，设备收到后不做任何操作；手机不得依赖未定义 Key 的行为。

规则
----

1. 本命令只允许手机 → 设备方向；设备不主动发送 0x15。
2. 0x15 属于特权通道，不参与常规业务状态机。手机在发送任何子命令前必须完成本地确认（例如密码校验），设备端不提供二次鉴权。
3. 每个 Key 的 Value 结构在该 Key 的版本内保持向后兼容：扩展字段只追加在末尾，接收方忽略未知尾部字段。
4. 设备对每个 Key 回同 Key 的响应，Value 固定为 1 字节状态码，见下表。设备不得因为未知子命令或校验失败而断开连接。
5. 0x15 的子命令可以改写持久化配置。设备应在写入前完成必要的完整性校验，写入失败时保留原配置，避免设备进入不可恢复状态。

.. list-table:: 响应状态码
   :header-rows: 1
   :widths: 14 26 60

   * - 取值
     - 名称
     - 说明
   * - ``0x00``
     - OK
     - 子命令执行成功
   * - ``0x01``
     - UNSUPPORTED_KEY
     - 设备未定义该 Key
   * - ``0x02``
     - NOT_IMPLEMENTED
     - Key 已定义，但设备尚未实现该子命令

.. list-table:: Key 定义
   :header-rows: 1
   :widths: 12 26 18 44

   * - Key
     - 名称
     - 方向
     - 用途
   * - ``0x01``
     - SYSTEM_CONFIG_UPDATE
     - 手机 → 设备
     - 更新系统配置（``SYSTEM_Config``）；Value 字段与分片方式待补充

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
     - SYSTEM_CONFIG_UPDATE / 更新系统配置
     - 手机 → 设备
     - ``15 00 01 <Length>`` + Value
     - Value 结构与更新流程待定义
   * -
     - SYSTEM_CONFIG_UPDATE / 状态响应
     - 设备 → 手机
     - ``15 00 01 00 01 02``
     - status=``0x02``，当前固件只识别 Key，写入流程待实现
