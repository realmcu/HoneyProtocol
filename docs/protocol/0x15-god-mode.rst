:tocdepth: 2

0x15 上帝权限命令
=================

.. container:: doc-status

   **草案**　特权调试通道。系统配置更新使用 REQUEST / READY / DATA / END / RESULT 五个 Key 完成分片传输与整包校验；镜像写入配置分区的流程待补充。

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

多字节整数均使用 Big-Endian。未定义的 Key 保留；设备收到未定义 Key 时回单字节 Value ``0x7F``\ （UNSUPPORTED_KEY）的响应，不做其他动作。

规则
----

1. 系统配置更新是一套完整的会话：手机发送 REQUEST → 设备回 READY → 手机连续发送 DATA → 手机发送 END → 设备回 RESULT。设备只有在 RESULT 返回“校验通过”后才允许应用镜像。
2. 同一时刻只允许一个更新会话。会话进行中收到新的 REQUEST，设备回 READY，``status = 0x01``\ （设备忙），原会话继续。
3. REQUEST 的 ``total_size`` 为镜像总字节数，有效范围 1～16384。超出范围时设备回 READY，``status = 0x02``\ （长度无效），不建立会话。
4. READY 返回设备接受的单帧 DATA 载荷上限 ``chunk_size``\ （第一版本固定 1024 字节）。手机按该值分片，最后一帧可以更短。
5. DATA 的 ``seq`` 从 ``0`` 开始按帧递增。设备检测到序号不连续、累计字节数超过 ``total_size`` 或会话不存在时，终止会话并回 RESULT，``status = 0x02``\ （数据不完整）。
6. END 携带整份镜像的 CRC32：多项式 ``0xEDB88320``\ ，初值 ``0xFFFFFFFF``\ ，最终结果取反。设备按收到的字节重新计算，并通过 RESULT 返回比较结果。
7. RESULT 的 ``status``：``0x00`` = 校验通过；``0x01`` = CRC32 不匹配；``0x02`` = 数据不完整或会话异常；``0x03`` = 没有活动会话。
8. 当前固件完成接收与整包校验，但还没有把镜像写入配置分区；写入流程随实现补充。手机不得仅凭 RESULT 判断配置已经生效。
9. BLE 断开时设备立即取消会话，不保留半包数据；重连后必须从新的 REQUEST 重新开始。
10. 一个 L2 帧只携带一个 Key。手机应在收到 READY 后再发第一个 DATA；END 之后不得再发 DATA。

.. list-table:: Key 定义
   :header-rows: 1
   :widths: 12 30 16 42

   * - Key
     - 名称
     - 方向
     - 用途
   * - ``0x01``
     - SYSTEM_CONFIG_UPDATE_REQUEST
     - 手机 → 设备
     - 开始会话，携带镜像总长度
   * - ``0x02``
     - SYSTEM_CONFIG_UPDATE_READY
     - 设备 → 手机
     - 设备接受或拒绝会话，返回分片上限
   * - ``0x03``
     - SYSTEM_CONFIG_UPDATE_DATA
     - 手机 → 设备
     - 携带序号与镜像分片
   * - ``0x04``
     - SYSTEM_CONFIG_UPDATE_END
     - 手机 → 设备
     - 数据发送结束，携带整包 CRC32
   * - ``0x05``
     - SYSTEM_CONFIG_UPDATE_RESULT
     - 设备 → 手机
     - 整包校验结果

.. list-table:: REQUEST 数据字段
   :header-rows: 1
   :widths: 20 12 68

   * - 字段
     - 大小
     - 说明
   * - total_size
     - 4 bytes
     - 镜像总字节数，1～16384，Big-Endian

.. list-table:: READY 数据字段
   :header-rows: 1
   :widths: 20 12 68

   * - 字段
     - 大小
     - 说明
   * - status
     - 1 byte
     - ``0x00`` = 接受；``0x01`` = 设备忙；``0x02`` = 长度无效
   * - chunk_size
     - 2 bytes
     - 单帧 DATA 载荷上限，仅 status = ``0x00`` 时有效；第一版本为 1024

.. list-table:: DATA 数据字段
   :header-rows: 1
   :widths: 20 12 68

   * - 字段
     - 大小
     - 说明
   * - seq
     - 2 bytes
     - 分片序号，从 ``0`` 开始递增，Big-Endian
   * - payload
     - 1～chunk_size bytes
     - 镜像数据；最后一帧可以小于 chunk_size

.. list-table:: END 数据字段
   :header-rows: 1
   :widths: 20 12 68

   * - 字段
     - 大小
     - 说明
   * - crc32
     - 4 bytes
     - 整包 CRC32，多项式 0xEDB88320，初值 0xFFFFFFFF，结果取反，Big-Endian

.. list-table:: RESULT 数据字段
   :header-rows: 1
   :widths: 20 12 68

   * - 字段
     - 大小
     - 说明
   * - status
     - 1 byte
     - ``0x00`` = 校验通过；``0x01`` = CRC32 不匹配；``0x02`` = 数据不完整；``0x03`` = 没有活动会话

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
     - REQUEST / 开始更新
     - 手机 → 设备
     - ``15 00 01 00 04 00 00 13 88``
     - total_size = 5000
   * - 0x02
     - READY / 接受会话
     - 设备 → 手机
     - ``15 00 02 00 03 00 04 00``
     - status = 0，chunk_size = 1024
   * -
     - READY / 设备忙
     - 设备 → 手机
     - ``15 00 02 00 03 01 04 00``
     - status = 1，原会话继续
   * - 0x03
     - DATA / 第一片
     - 手机 → 设备
     - ``15 00 03 <Length> 00 00`` + payload
     - seq = 0，后接最多 1024 字节镜像数据
   * - 0x04
     - END / 发送结束
     - 手机 → 设备
     - ``15 00 04 00 04 12 34 56 78``
     - crc32 = 0x12345678
   * - 0x05
     - RESULT / 校验通过
     - 设备 → 手机
     - ``15 00 05 00 01 00``
     - status = 0；其他取值见 RESULT 字段表
