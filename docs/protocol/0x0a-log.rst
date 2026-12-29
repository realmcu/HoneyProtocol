:tocdepth: 2

0x0A 日志命令
=============

.. container:: doc-status

   **第一版本**\ 　联调实时日志；本命令只定义日志发送格式，不定义打开/关闭命令。崩溃栈见 :doc:`Dump Stack 命令 <0x08-dump-stack>`。

.. _cmd-0a-section-1:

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
     - 0A 00
     - ``0A 00`` = Command 0x0A，Version 0
   * - Key
     - 1B
     - 0x03
     - 日志发送：手表 → 手机
   * - Length
     - 2B
     - —
     - Value 字节数（大端）
   * - Value
     - 0～499B
     - —
     - 日志内容：文本或固件自定义的原始字节

.. _cmd-0a-section-2:

规则
----

1. 日志只由手表向手机单向发送；协议不定义打开/关闭命令，也不要求 L2 回应。
2. 日志内容由固件原样输出（文本或固件自己的格式），SDK 不解析、不拆行，按收到的顺序把原始字节追加到文件；文件命名与保存路径由 App 决定。
3. 一帧最多 499 字节，可以带多行；一行太长时固件可以拆到多帧，SDK 按顺序拼接。
4. 日志会占用蓝牙带宽、增加功耗；是否发送由固件或上层业务决定，接收期间其它命令照常收发。

.. _cmd-0a-section-3:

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
   * - 0x03
     - 日志发送 / 单行
     - 手表 → 手机
     - ``0A 00 03 00 12 5B 49 5D 20 62 6C 65 3A 20 6C 6F 67 69 6E 20 6F 6B 0A``
     - 日志内容 0～499 字节，固件原样输出，SDK 按原始字节存文件。示例：``[I] ble: login ok`` 后接换行
   * - 
     - 日志发送 / 多行
     - 手表 → 手机
     - ``0A 00 03 00 22 5B 57 5D 20 68 72 3A 20 73 69 67 6E 61 6C 20 77 65 61 6B 0A 5B 49 5D 20 68 72 3A 20 72 65 74 72 79 0A``
     - 一帧可以带多行，行之间用换行（0A）分隔。示例：两行
