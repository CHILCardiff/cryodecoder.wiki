This page describes Level 1 (L1) blocks in the CHIL packet format. As a minimum, each L1 block must contain the block identifier (1 byte) which describes the type of the L1 block and a payload length (1 byte) which describes the number of bytes to follow.

## List of valid L1 blocks
The table below provides an overview of all of the valid L1 blocks. 

| Block identifier | Length | Description                                            |
| :--------------- | :----- | :----------------------------------------------------- |
| 'A' (`0x40`)     | 12     | LSM303AGR eCompass data                                |
| 'C' (`0x43`)     | 7      | EC, temperature and auxiliary data                     |
| 'E' (`0x45`)     | 8      | Temperature and pressure                               |
| 'E' (`0x45`)     | 12     | Temperature, pressure and relative humidity with SHT30 |
| 'P' (`0x50`)     | 13     | Keller pressure sensor data                            |

## `C` - EC, Temp. and Battery
This is a common block across many - if not all - CHIL instruments to report electrical conductivity and temperature measurements. It also includes auxiliary data which describe the order of measurement and local battery voltage.

| Length (bytes) | Description       | Value or example              |
| :------------- | :---------------- | :---------------------------- |
| 1              | Block indentifier | 'C'                           |
| 1              | Block length      | 7                             |
| 1              | Sequence number   | 0 to 255                      |
| 2              | Battery voltage   | 3890                          |
| 2              | EC sensor         | 0 to 4095                     |
| 2              | TMP117            | 3200 (equivalent to 25 deg C) |

> [!NOTE]
> TODO - Add reference to conversion formulas.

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

> [!NOTE]
> TODO - Add reference to conversion and decoding formulas.

## `A` - LSM303AGR eCompass data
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

> [!NOTE]
> TODO - Add reference to conversion formulas or methodology.

## `E` - Receiver environmental data
This block reports data from the environmental sensors integrated with the CHIL datalogger. 

| Length (bytes) | Description                     | Example        |
| :------------- | :------------------------------ | :------------- |
| 1              | Block indentifier               | 'E'            |
| 1              | Block length                    | 8              |
| 4              | Barometric pressure from MS5607 | IEEE 754 float |
| 4              | PCB temperature from MS5607     | IEEE 754 float |

If an SHT30 sensor is available, the length of the block is modified and the temperature and relative humidity are reported in addition to the values from the onboard MS5607 sensor.

| Length (bytes) | Description                     | Example        |
| :------------- | :------------------------------ | :------------- |
| 1              | Block indentifier               | 'E'            |
| 1              | Block length                    | 12             |
| 4              | Barometric pressure from MS5607 | IEEE 754 float |
| 4              | PCB temperature from MS5607     | IEEE 754 float |
| 2              | External temperature from SHT30 | 0 to 65,535    |
| 2              | Relative humidity from SHT30    | 0 to 65,535    |

> [!NOTE]
> TODO - Add reference to conversion formulas.

## `T` - CTi TILT-05 tilt sensor 
This block reports data from the [CTi TILT-05](https://ctisensors.com/Documents/TILT-05-Datasheet.pdf) tilt sensor. 

| Length (bytes) | Description       | Example         |
| :------------- | :---------------- | :-------------- |
| 1              | Block indentifier | 'T'             |
| 1              | Block length      | 10              |
| 2              | Accelerometer X   | -2,000 to 2,000 |
| 2              | Accelerometer Y   | -2,000 to 2,000 |
| 2              | Accelerometer Z   | -2,000 to 2,000 |
| 2              | Pitch             | -1800 to 1800   |
| 2              | Roll              | -1800 to 1800   |

Accelerometer X, Y and Z are reported in units of mg. Pitch and roll are reported in units of one tenth of a degree.