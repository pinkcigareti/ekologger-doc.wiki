For type definitions please see rpcdef.h file

# Notes
* Only single UART peripheral (USB, EKONNECT) can work at one time. To determine which one is to use, device will listen all rx pins, waiting until one of them goes to low state, which is indicating that transmission is started, only after that device peripheral is initialized and is capable of receiving actual data. This results losts of first bytes sequences. So recommended way of starting ECO-E / RPC protocol communication is to send ping commands until device responds to it to ensure that UART has been successfully initialized. 
* After ECO-E protocol communication is started and master has not sent any requests in ~5 seconds, UART peripheral gets uninitialized and device starts listening rx pins again
* eKologger supports UART baudrate up to 115200. But default value is set to 9600 which is default for ECO-E protocol. User can set higher baudrate using ECO-E protocol set speed command. This can drastically improve RPC / ECO-E protocol communication speed. Especially when reading large files from internal filesystem.
