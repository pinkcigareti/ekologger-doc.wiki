Base UUID for ekologger devices is 0000xxxx-10ae-4c36-9a27-96bcd4c7f835, where xxxx is service or characteristic uuid

# Note 
For correct work client must support Bluetooth Low Energy Data Length Extension (DLE) which is presented since Bluetooth 4.2.  

# **Services**

## Standart Bluetooth low energy services
| Name | UUID | 
|---|---|
| Device Information Service | 180A |
| Service Changed Characteristic | 2A05 |
| Battery Level State | 2A1B |
## Custom Services
# Device ID and state service (UUID 01000000)
| Characteristic name  | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Firmware ID  | 01000100 | EseBasicFirmwareID| sizeof(EseBasicFirmwareID) | Read | No | Returns EseBasicFirmwareID struct |
| Software ID channel 1 | 01000200 | EseSoftwareInfo| sizeof(EseSoftwareInfo) | Read | No | Returns EseSoftwareInfo struct for channel 1 |
| Software ID channel 2 | 01000201 | EseSoftwareInfo| sizeof(EseSoftwareInfo) | Read | No | Returns EseSoftwareInfo struct for channel 1 |
| Health channel 1 | 01000300 | uint32_t | 4 | Read | No | Returns device health state from channel 1 |
| Health, channel 2 | 01000301 | uint32_t | 4 | Read | No | Returns device health state from channel 2 |
| Power Status   | 01000400| EsePowerStatus| sizeof(EsePowerStatus) | Read / Notify | No | On read Returns EsePowerStatus struct / on notify sends PowerStatus struct after each internal device power status change
| Date Time | 01000500 | int64_t | 8 | Read/Notify/Write | No | On read will return current device date time in ms passed since 01.01.2000. On write sets device date time to written value. On notify sends device date time in 1 second interval |
| Device Workmode, channel 1 | 01000600| uint32_t| 4 | Read / Write / Notify | No | Get / Set device workmode for channel 1  |
| Device Workmode  channel 2) | 01000601| uint32_t| 4 | Read/Write/Notify | No | Get / Set device workmode for channel 2  |
| Find me | 01000700 | None | 0 | Write | No | Request Find me procedure 
| Sensors presence, channel 1 | 01000800 | uint8_t | 1 | Read | No | Get sensors presence on channel 1
| Sensors presence, channel 2 | 01000801 | uint8_t | 1| Read | No | Get sensors presence on channel 2

# Device data access and control service (UUID 0200)

| Characteristic name  | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Live Data Channel 1 | 02000200| MeteoLiveData_t | 81 | Read | No | Returns MeteoLiveData_t struct from channel 1 |
| Live Data Channel 2 | 02000201| MeteoLiveData_t | 81 | Read | No | Returns MeteoLiveData_t struct from channel 2 |
| Live Data save | 02000300 | None | 0 | Write | No | On write saves current data to internal device storage | 
| Live Data stats period | 02000400 | int64_t | 8 | Read / Write | No |  On read returns time passed since stats session started. On write resets stats session and saves it to internal storage
| Live Data trends Channel 1 | 02000800 | uint32_t | 4 | Read / Notify | No | Read livedata trend bitfield for channel 1 |
| Live Data trends Channel 2 | 02000801 | uint32_t | 4 | Read / Notify | No | Read livedata trend bitfield for channel 2 |

# Device persistent data access service (UUID 03000000)

| Characteristic name  | UUID | Type In/Out | Size in bytes In/Out | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Persistent node count | 03000100| uint32 | 4 | Write| No | When 0 is written server will format internal filesystem |
| Dir list | 03000500| input(char string) / output(FsItemResult or uint16_t) | input(variable) / output(sizeof(FsItemResult) or uint16_t)  |  Write / Read | No |  List all directory items in selected path  |
| Fs item delete | 03000501 | input( null terminated char string) / output(uint16_t) | input(variable) / output(2) | Write / Read | No | Delete selected directory or file. If path is directory, all files in this directory will be deleted |
| File system space info  | 03000502 | FsSpaceInfo| sizeof(FsSpaceInfo) | Read | No | Read File system memory information |
| File read  | 03000503| input(null terminated char string) output(FsFileReadRequest or file chunk as array of bytes) | variable | Write / Read | No | Read selected file in chunks |


# Ready-to-use live data service (UUID 05000000)
| Characteristic name | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ----| ----| ---| ----| ---- | ---- |----|
| Temperature C, channel 1 | 05000400| float32 | 4  | Read/Notify | No | Read measured temperature from channel 1 |
| Temperature C, channel 2 | 05000401| float32 | 4  | Read/Notify | No | Read measured temperature from channel 2 |
| Relative humidity %, channel 1 | 05000500| float32 | 4 | Read/Notify | No |Read measured humidity from channel 1|
| Relative humidity %, channel 2 | 05000501| float32 | 4 | Read/Notify | No |Read measured humidity from channel 2|
| Pressure GPa, channel 1 | 05000700| float32 | 4 |Read/Notify |No | Read measured pressure from channel 1 |
| Pressure GPa, channel 2 | 05000701| float32 | 4 |Read/Notify |No | Read measured pressure from channel 2 |
| Velocity m/s, channel 1  | 05000800| float32 | 4 | Read/Notify |No  |Read measured wind velocity from channel 1 |
| Velocity m/s, channel 2 | 05000801| float32 | 4 | Read/Notify |No |Read measured wind velocity from channel 2 |
| Wbgt index C | 05000900| float32 | 4 |Read/Notify |No |Read measured wbgt index |


# Ready-to-use live data stats service - minimums (UUID 06000000)
| Characteristic name | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ----| ----| ---| ----| ---- | ---- |----|
| Temperature C, channel 1 | 06000400| float32 | 4  | Read/Notify | No | Read minimum measured temperature from channel 1 |
| Temperature C, channel 2 | 06000401| float32 | 4  | Read/Notify | No | Read minimum measured temperature from channel 2 |
| Relative humidity %, channel 1 | 06000500| float32 | 4 | Read/Notify | No |Read minimum measured humidity from channel 1|
| Relative humidity %, channel 2 | 06000501| float32 | 4 | Read/Notify | No |Read minimum measured humidity from channel 2|
| Pressure GPa, channel 1 | 06000700| float32 | 4 |Read/Notify |No | Read minimum measured pressure from channel 1 |
| Pressure GPa, channel 2 | 06000701| float32 | 4 |Read/Notify |No | Read minimum measured pressure from channel 2 |
| Velocity m/s, channel 1  | 06000800| float32 | 4 | Read/Notify |No  |Read minimum measured wind velocity from channel 1 |
| Velocity m/s, channel 2 | 06000801| float32 | 4 | Read/Notify |No |Read minimum measured wind velocity from channel 2 |
| Wbgt index C | 06000900| float32 | 4 |Read/Notify |No |Read minimum measured wbgt index |


# Ready-to-use live data stats service - maximums (UUID 07000000)
| Characteristic name | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ----| ----| ---| ----| ---- | ---- |----|
| Temperature C, channel 1 | 07000400| float32 | 4  | Read/Notify | No | Read maximum measured temperature from channel 1 |
| Temperature C, channel 2 | 07000401| float32 | 4  | Read/Notify | No | Read maximum measured temperature from channel 2 |
| Relative humidity %, channel 1 | 07000500| float32 | 4 | Read/Notify | No |Read maximum measured humidity from channel 1|
| Relative humidity %, channel 2 | 07000501| float32 | 4 | Read/Notify | No |Read maximum measured humidity from channel 2|
| Pressure GPa, channel 1 | 07000700| float32 | 4 |Read/Notify |No | Read maximum  measured pressure from channel 1 |
| Pressure GPa, channel 2 | 07000701| float32 | 4 |Read/Notify |No | Read maximum measured pressure from channel 2 |
| Velocity m/s, channel 1  | 07000800| float32 | 4 | Read/Notify |No  |Read maximum measured wind velocity from channel 1 |
| Velocity m/s, channel 2 | 07000801| float32 | 4 | Read/Notify |No |Read maximum measured wind velocity from channel 2 |
| Wbgt index C | 07000900| float32 | 4 |Read/Notify |No |Read maximum measured wbgt index |


# Ready-to-use live data stats service - average (UUID 08000000)
| Characteristic name | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ----| ----| ---| ----| ---- | ---- |----|
| Temperature C, channel 1 | 08000400| float32 | 4  | Read/Notify | No | Read average measured temperature from channel 1 |
| Temperature C, channel 2 | 08000401| float32 | 4  | Read/Notify | No | Read average measured temperature from channel 2 |
| Relative humidity %, channel 1 | 08000500| float32 | 4 | Read/Notify | No |Read average measured humidity from channel 1|
| Relative humidity %, channel 2 | 08000501| float32 | 4 | Read/Notify | No |Read average measured humidity from channel 2|
| Pressure GPa, channel 1 | 08000700| float32 | 4 |Read/Notify |No | Read average measured pressure from channel 1 |
| Pressure GPa, channel 2 | 08000701| float32 | 4 |Read/Notify |No | Read average measured pressure from channel 2 |
| Velocity m/s, channel 1  | 08000800| float32 | 4 | Read/Notify |No  |Read average measured wind velocity from channel 1 |
| Velocity m/s, channel 2 | 08000801| float32 | 4 | Read/Notify |No |Read average measured wind velocity from channel 2 |
| Wbgt index C | 08000900 | float32 | 4 |Read/Notify |No |Read average measured wbgt index |

# Device state and settings (UUID - c6a8c6a8-17c7-411d-94df-5c486558f0f5)
| Characteristic name | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ----| ----| ---| ----| ---- | ---- |----|
| Logger interval | c6a86024 | uint32_t | 4  | Read/Write | No | Get / Set logger intrerval in seconds. 0 - means logger is disabled |
| Display auto off internval | c6a86025| uint16_t | 2  | Read/Write | No | Get / Set display auto off intrerval in seconds. 0 - means display is always on |
| Display contrast | c6a86026 | uint8_t | 1 | Read/Write | No | Get / Set display contrast|
| Screens autoswitch configuration | c6a86027 | uint16_t | 2 | Read/Write | No | Get / Set screens autoswitch configuration. 0 - screen autoswitch is disabled completly |
| Ta average tmo, channel 1 | c6a86028 | uint32_t | 4 |Read/Write |No | Get / Set ta averaging tmo in seconds for channel 1 |
| Ta average tmo, channel 2 | c6a86029 | uint32_t | 4 |Read/Write |No | Get / Set ta averaging tmo in seconds for channel 2 |





# Device Filesystem access characteristics description
For fs system code descriptions see this https://github.com/pinkcigareti/ekologger-doc/wiki/Filesystem-operation-codes

## !!! If device hangs after read or write to Device persistent data access service characteristic try to format filesystem by writing 0 to Persistent node count characteristic. 

## Dir list 
Steps to receive directory items:
1. Write null terminated char string that represents absolute path. For example, to list all items in root directory items write "/". 
2. Then read characteristic. It will will respond with FsItemResult or uint16_t fs result code > 0 if some error happened or with fs result code == 0 if no more items left in selected directory
3. Repeat step 2 until uint16_t fs result code is received

## Fs item delete
Steps to delete server file:
1. Write null terminated char string that represents absolute path to file or directory. Then read uint16_t that represents operation result code. **Note!!! If directory is not empty, all files and directories inside will be deleted**

## File read
Steps to read server file:
1. Write null terminated char string that represents absolute path to file. 
2. Read FsFileReadRequest struct from characteristic. This struct contains uint16_t fs operation result code and total count of file chunks that will be sent in the next step. 
3. Next read response will contain chunk of file as byte array. Perform read operation until server responds with empty read response, meaning that all file chunks are sent. 
4. To reset file read operation go to 1 step

