# Overview

WIZ850io is an compact-sized network module that includes W5500(TCP/IP & Ethernet MAC & PHY) & MAG-JACK (RJ45 with X’FMR) with other glue logics. As it is hardware compatible with WIZ820io, you can easily replace the WIZ820io with WIZ850io just by updating the firmwware.  
  
<img width="400px" src="https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/3dad7a6e-0097-48d3-91c8-791846a2d933">   

<img width="400px" src="https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/687d0b10-239a-471f-8089-f00174984767">    

<img width="400px" src="https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/0e4f9eba-ce92-4e41-bc40-5d7bbef70253">    
 
<img width="400px" src="https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/f494532d-0426-4790-a959-d6f9e0231ec5">    

# Key Features  

- Plugin Network Module.   
- Hardware compatible with WIZ820io.   
- Usable without H/W design for W5500, Transformer & RJ45.   
- Fast evaluation for W5500 & MCU in the target board.   
- Support high speed SPI interface.   
- Support power down mode and Wake-on-LAN function  
- Very small form factor : 23mm x 25mm x 18mm   
- 1 x 6, 2.54mm Pin Header x 2   

# Pin Assignment  

<img width="400px" src="https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/fcda7001-c7cd-4885-804f-fb2d64e5e954">  

Download Full DataSheet and Manual: https://www.wiznet.io/product-item/wiz850io/

# Pin Description   

<html>
<body>
<!--StartFragment-->

Pin No. |   | Pin Type | Pin Name | Description
-- | -- | -- | -- | --
J1 | 1 | P | GND | Ground
::: | 2 | P | GND | Ground
::: | 3 | I | MOSI | SPI Master Out Slave InThis pin is used for SPI MOSI signal pin
::: | 4 | I | SCLK | SPI ClockThis pin is used for SPI Clock Signal pin
::: | 5 | I | SCNn | SPI Slave SelectThis pin is used for SPI Slave Select Signal Pin when using SPI interface
::: | 6 | I | INTn | W5500 Interrupt : Low activityThis pin is used for indicating event like socket TCP connection, disconnection, data receiving timeout, WOL(Wake on Lan) and so on occurred in W5500 inside WIZ550io.The interrupt is cleared by writing IR register or Sn_IR. All interrupts are maskable.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

Pin No. |   | Pin Type | Pin Name | Description
-- | -- | -- | -- | --
J2 | 1 | P | GND | Ground
::: | 2 | P | 3.3V | Power : 3.3V power supply
::: | 3 | P | 3.3V | Power : 3.3V power supply
::: | 4 | - | NC | Not Connect
::: | 5 | I | RSTn | Reset : Low activityHold at least 500us after asserted to LOW and keep HIGH until next Reset needed.
::: | 6 | O | MISO | SPI Master In Slave OutThis pin is used for SPI MISO signal pin

<!--EndFragment-->
</body>
</html>

User need to wait for 50ms after this pin is changed to HIGH to communicate with WIZ850io. (Refer to 5. Timing Diagram)

# SPI Operations

As WIZ850io consists of W5500 and others, SPI operation of WIZ850io follows one of W5500. For more information about SPI operation of WIZ850io, please refer to [W5500 Datasheet](https://docs.wiznet.io/Product/iEthernet/W5500/datasheet).   

# Timing Diagram  

## Reset Timing   

<img width="400px" src="https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/668bffee-47ad-483a-8c28-7e8cd604a190">

<html>
<body>
<!--StartFragment-->

Symbol | Description | Min | Max
-- | -- | -- | --
TRC | Reset Cycle Time | 500us | -
TPL | Internal Auto Configuration Time | - | 50ms

<!--EndFragment-->
</body>
</html>


## SPI Timing   

<img width="400px" src="https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/0e1de4f5-1bde-4cc5-851e-80b5026ffe69">

<html>
<body>
<!--StartFragment-->

Symbol | Description | Min | Max | Units
-- | -- | -- | -- | --
Fsck | SCLK Clock Frequency | - | 80 | MHz
TWH | SCLK High duration | 6 | - | ns
TWL | SCLK Low duration | 6 | - | ns
TCS | nSCS High duration | 5 | - | ns

<!--EndFragment-->
</body>
</html>

# Dimension

<img width="400px" src="https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/4d8ff17f-47fa-485e-9f88-9720aa3c6349">
