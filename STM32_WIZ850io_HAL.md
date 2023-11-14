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

# Install WizNet Drivers On STM32 Project

Go to link bellow for download orginal wiznet w5500 chipset drivers.     
https://www.wiznet.io/product-item/w5500/  

the WIZnet IOLibrary is a set of libraries provided by WIZnet for their WIZnet devices, particularly for their Internet of Things (IoT) modules and chips. These devices often include embedded Ethernet controllers and are used to enable network connectivity in various embedded systems.    

The iolibrary.h header file is likely part of the IOLibrary and may contain declarations and definitions necessary for interfacing with WIZnet devices. It typically provides functions and structures that facilitate communication over Ethernet, TCP/IP, and other networking protocols.    

To get detailed and up-to-date information about iolibrary.h or any other WIZnet libraries, it's recommended to refer to the official documentation provided by WIZnet. The documentation usually includes information about the functions, data structures, and usage examples for the library, helping developers integrate WIZnet devices into their projects.    

Please check WIZnet's official website or contact their support for the latest documentation and resources related to the IOLibrary and the iolibrary.h header file. Keep in mind that developments and updates may have occurred since my last update in January 2022.    

The WIZnet IOLibrary is designed to provide a set of libraries and drivers that can be used with various microcontrollers to enable communication with WIZnet devices, such as their IoT modules and chips. The library is typically written in C to ensure portability and ease of integration into different embedded systems.    

The IOLibrary is not tied to a specific microcontroller but is intended to be adaptable to a range of microcontroller architectures. It provides a common set of functions and abstractions for communication over Ethernet and TCP/IP, allowing developers to interface with WIZnet devices using a consistent API.    

When using the IOLibrary, you may need to adapt some platform-specific details, such as configuring pins, setting up interrupts, or handling hardware-specific nuances, depending on the microcontroller you are using. However, the core communication and protocol-handling code provided by the IOLibrary remains consistent.    

To use the IOLibrary with a specific microcontroller, you would typically include the appropriate header files, link against the library, and implement any necessary platform-specific code or configurations. Always refer to the documentation provided by WIZnet for details on how to use the IOLibrary with your particular microcontroller and development environment.       

Download ioLibrary_Driver at this bellow link:   
https://github.com/Wiznet/ioLibrary_Driver   

![image](https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/797aa675-7e1f-46c6-929c-54ff9851a7ca)

Go to the Ethernet directory and copy these file/directory to your src directory of STM32 Project.       
- `socket.c` file    
- `socket.h` file   
- `wizchip_conf.c` file  
- `wizchip_conf.h` file   
- `W5500` directory   

save these file/directory in a folder named ioLibrary_w5500.    

![image](https://github.com/GitMasterNikanjam/ARM_utility/assets/19185155/4e6e344c-91cd-4b00-86a3-4da6d2cea2ba)

Add Library Files:   

Create a new folder in your project directory to store the library files if one doesn't exist.
Copy the library files (header files and source files) into this folder. Ensure that you have the correct versions of the library compatible with your STM32CubeMX project.   

Include Library Files in uVision:      

In uVision, right-click on your project in the "Project" tab and select "Options for Target..."    
Under the "C/C++" tab, click on "Include Paths."    
Add the path to the folder containing your library files.     

Add Library Source Files to Project:   

Back in the uVision project window, right-click on the "Source Group" where you want to add the library files.   
Choose "Add Existing Files to Group..." and select the library source files.     