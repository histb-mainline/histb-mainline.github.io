Bootreg
=======

This page describes the layout of register initialization tables ``*.reg``.

.. seealso::
  For the location of register initialization tables in S40 ``fastboot.bin`` images, see :doc:`bootloader`.

V1.1.0 and V1.1.1
-----------------

Both formats contain two lists of fixed-size entries.
On normal boot, :doc:`../vendor/fastboot` processes the first list before DDR training and the second later in the boot sequence.

.. table:: V1.1.0 and V1.1.1 header layout

  +---------------+---------------+-----------------+------------------+--------------------------------+--------------------------+
  | V1.1.0 Offset | V1.1.1 Offset | Name            | Size             | Description                    | Possible value           |
  +===============+===============+=================+==================+================================+==========================+
  | ``0x0000``    | ``0x0000``    | ``REG_VERSION`` | ``0x0010``       | Register table format version  | ``v1.1.0`` or ``v1.1.1`` |
  +---------------+---------------+-----------------+------------------+--------------------------------+--------------------------+
  | ``0x0010``    | ``0x0010``    | ``ITEM1``       | ``0x0004``       | First list offset, ``__le32``  | ``0x00a0``               |
  +---------------+---------------+-----------------+------------------+--------------------------------+--------------------------+
  | ``0x0014``    | ``0x0014``    | ``ITEM2``       | ``0x0004``       | Second list offset, ``__le32`` |                          |
  +---------------+---------------+-----------------+------------------+--------------------------------+--------------------------+
  |               | ``0x0040``    | ``XLS_VERSION`` | ``0x0008``       | Spreadsheet version            | ``v1.4.2``               |
  +---------------+---------------+-----------------+------------------+--------------------------------+--------------------------+
  | ``0x0040``    | ``0x0048``    | ``REG_TIME``    | ``0x0014``       | Generation time                |                          |
  +---------------+---------------+-----------------+------------------+--------------------------------+--------------------------+
  | ``0x0054``    | ``0x005c``    | ``REG_NAME``    | ``REG_NAME_LEN`` | ``*.reg`` file name            |                          |
  +---------------+---------------+-----------------+------------------+--------------------------------+--------------------------+

Each list ends with a 16-byte entry with all four fields set to zero. An empty list starts with this entry.

.. code-block:: c

  struct regentry {
    __le32 addr;   /* register address */
    __le32 value;  /* value to write or wait for */
    __le32 delay;  /* number of NOP loop iterations */
    __le32 attr;
  } __packed;

.. table:: Bit fields in ``attr``

  +-------------+-------------+------------------------------------+
  | Write bits  | Read bits   | Description                        |
  +=============+=============+====================================+
  | ``[0]``     | ``[16]``    | Operation flag                     |
  +-------------+-------------+------------------------------------+
  | ``[1]``     | ``[17]``    | Execute on resume from suspend     |
  +-------------+-------------+------------------------------------+
  | ``[2]``     | ``[18]``    | Execute on normal boot             |
  +-------------+-------------+------------------------------------+
  | ``[7:3]``   | ``[23:19]`` | Field width minus one              |
  +-------------+-------------+------------------------------------+
  | ``[15:11]`` | ``[31:27]`` | Index of the least significant bit |
  +-------------+-------------+------------------------------------+

Fastboot checks bits 2 and 18 on normal boot, or bits 1 and 17 on resume. A write takes precedence over a read. The delay loop runs even if neither bit is set.

For a partial write, Fastboot clears the selected field, then ORs ``value << start`` into the register, where ``start`` is the field's least significant bit index. It does not mask ``value`` to the field width, so higher bits can also be set. A read polls the selected field until it equals ``value``.

V120
----

The ``v120`` format groups variable-length register operations by module and base address.

.. table:: V120 header layout

  +------------+--------------------+------------------+---------------------------------+--------------------------+
  | Offset     | Name               | Size             | Description                     | Possible value           |
  +============+====================+==================+=================================+==========================+
  | ``0x0000`` | ``REG_VERSION``    | ``0x0004``       | Register table format version   | ``v120``                 |
  +------------+--------------------+------------------+---------------------------------+--------------------------+
  | ``0x0004`` | ``XLS_VERSION``    | ``0x0006``       | Spreadsheet version             | ``v1.5.1``               |
  +------------+--------------------+------------------+---------------------------------+--------------------------+
  | ``0x000a`` | ``MODULE1_OFFSET`` | ``0x0002``       | First module offset, ``__le16`` | ``0x005c`` or ``0x0060`` |
  +------------+--------------------+------------------+---------------------------------+--------------------------+
  | ``0x000c`` | ``REG_TIME``       | ``0x0014``       | Generation time                 |                          |
  +------------+--------------------+------------------+---------------------------------+--------------------------+
  | ``0x0020`` | ``REG_NAME``       | ``REG_NAME_LEN`` | ``*.reg`` file name             |                          |
  +------------+--------------------+------------------+---------------------------------+--------------------------+

Each module contains zero or more register groups. Module and group lengths count payload bytes only. The next module starts on a 4-byte boundary. A zero length with nonzero flags denotes an empty module. Only an all-zero 4-byte module header ends the table.

.. code-block:: c

  struct reg_module {
    u8 reserved;
    u8 flags;    /* [7:4] module type, [3] power-on, [2] resume, [1] non-CA, [0] CA */
    __be16 len;
    u8 groups[];
  } __packed;

  struct reg_group {
    u8 base[3];  /* bits [31:8] of the base address, most significant byte first */
    __be16 len;
    u8 entries[];
  } __packed;

  struct reg_entry {
    u8 op;       /* [7:2] word offset, [0] 0: write, 1: read */
    u8 field;    /* [7:5] value length in bytes, [4:0] starting bit */
    u8 width;    /* [7:5] delay length in bytes, [4:0] field width minus one */
    u8 data[];   /* value followed by delay, both big-endian */
  } __packed;

For writes, the delay specifies how long to wait after updating the register. For reads, it limits the number of polling attempts. If the read delay is zero, some implementations poll indefinitely while others use a default timeout.

Module type ``0`` applies to all boot media. Other types select a boot medium, e.g. ``1`` for SPI, ``2`` for NAND and ``3`` for eMMC.

To obtain the register address, append a zero byte to ``base`` and add the word offset multiplied by four. For example, ``base = {0xf8, 0xa2, 0x20}`` and ``op = 0xc8`` select a write to ``0xf8a220c8``.
