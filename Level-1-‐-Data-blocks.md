This page describes Level 1 (L1) blocks in the CHIL packet format.

## List of valid L1 blocks
| Block identifier | Length | Description                        |
| ---------------- | ------ | ---------------------------------- |
| 'C'              | 7      | EC, temperature and auxiliary data |
| 'P'              | 13     | Keller pressure sensor data        |
| 'A'              | 12     | LSM303AGR eCompass data            |

## `C` - Electrical conductivity, temperature and battery voltage
This is a common block across many - if not all - CHIL instruments to report electrical conductivity and temperature measurements. It also includes auxiliary data which describe the order of measurement and local battery voltage.

| Length (bytes) | Description       | Value or example              |
| :------------- | :---------------- | :---------------------------- |
| 1              | Block indentifier | 'C'                           |
| 1              | Block length      | 7                             |
| 1              | Sequence number   | 0 .. 255                      |
| 2              | Battery voltage   | 3890                          |
| 2              | EC sensor         | 0 .. 4096                     |
| 2              | TMP117            | 3200 (equivalent to 25 deg C) |

## `K` - Keller pressure sensor
This block describes data from the Keller 4LD, 7LD and 7LHPD pressure sensors. As well as pressure, the block reports the temperature from the pressure sensor and the scaling values used to convert the digitised readings to physical values.

| Length (bytes) | Description                         | Example          |
| :------------- | :---------------------------------- | :--------------- |
| 1              | Block indentifier                   | 'P'              |
| 1              | Block length                        | 13               |
| 2              | Pressure sensor value               | 16,384 to 49,152 |
| 2              | Temperature sensor value            | 16,384 to 49,152 |
| 1              | Date of manufacture and sensor type | 0111 0100        |
| 4              | Pressure min. scaling               | IEEE 754 float   |
| 4              | Pressure max. scaling               | IEEE 754 float   |

## 'A' - LSM303AGR eCompass data
This block represents data from the integrated magnetometer and accelerometer in the LSM303AGR eCompass sensor.

| Length (bytes) | Description       | Example     |
| :------------- | :---------------- | :---------- |
| 1              | Block indentifier | 'A'         |
| 1              | Block length      | 12          |
| 2              | Magnetometer X    | 0 to 65,535 |
| 2              | Magnetometer Y    | 0 to 65,535 |
| 2              | Magnetometer Z    | 0 to 65,535 |
| 2              | Accelerometer X   | 0 to 65,535 |
| 2              | Accelerometer Y   | 0 to 65,535 |
| 2              | Accelerometer Z   | 0 to 65,535 |

