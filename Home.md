Welcome to **cryodecoder**! This Wiki describes the packet format for CHIL instruments and provides Python software to decode them.

## Overview 
The packet definitions for CHIL instruments are split into three levels **L1**, **L2** and **L3** packets which describe sensor data, the data origin and where it was collated. This abstraction is designed to allow for an extensible and adaptive packet format which can be applied to the different types of instruments within the CHIL family.

### Level 1 (L1) data
Level 1 data encompasses direct observations from sensors or system variables, for example the temperature observed with a [TMP117](https://www.ti.com/lit/gpn/tmp117) temperature sensor or the acceleration and magnetic field strength recorded in the XYZ axes by an [LSM303AGR](https://www.st.com/resource/en/datasheet/lsm303agr.pdf) eCompass chip.

Each variable length block begins with an identifier and a length field (each 1 byte) which describe the type of data to follow. The length field describes the length of the **L1** block in bytes, exclusive of the identifier and length field bytes.

| Parameter | Identifier | Length to follow | Payload                                |
| :-------- | :--------- | :--------------- | :------------------------------------- |
| *Length*  | 1 byte     | 1 byte           | N bytes                                |
| *Example* | 'K'        | 9                | Pressure, temperature and scaling data |

Valid L1 identifiers and the expected structure of the payload are described [here](wiki/Level-2-‐-Origin-blocks).

### Level 2 (L2) data
### Level 3 (L3) data