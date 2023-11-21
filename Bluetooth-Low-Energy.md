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
# Device ID and state service (UUID 0100)
| Characteristic name  | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Device Id  | 0101 | OldDeviceId_t | sizeof(OldDeviceId_t) | Read | No | Returns OldDeviceId_t struct |
| Software Info | 0102 | SoftwareInfo_t | sizeof(SoftwareInfo_t) | Read | No | Returns SoftwareInfo struct 
| Power Status   | 0104 | PowerStatus_t | sizeof(PowerStatus_t) | Read/Notify | No | On read Returns PowerStatus struct / on notify sends PowerStatus struct after each internal device power status change
| Date Time | 0105  | int64_t | 8 | Read/Notify/Write | No | On read will return current device date time in ms passed since 01.01.2000. On write sets device date time to written value. On notify sends device date time in 1 second interval |
| Device Workmode | 0106 | DeviceSettings_t | 4 | Read/Write/Notify | No | Set/Read current Device Settings struct. On notify send updated DeviceSetting_t after each internal settings change  |
| Find Me         | 0107 | any | variable | Write | No | Request Device Find me procedure |


# Device data access and control service (UUID 0200)

| Characteristic name  | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Live Data Ready | 0201 | uint8 | 1 | Read | No |Returns 1 if Live Data is ready, otherwise returns 0
| Live Data | 0202| MeteoLiveData_t[2] | 162 | Read | No | Returns MeteoLiveData_t[2] struct |
| Live Data save | 0203| any | variable | Write | No | On write saves current MeteoLiveData_t[2] struct to internal storage | 

# Device persistent data access service (UUID 0300)

| Characteristic name  | UUID | Type In/Out | Size in bytes In/Out | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Persistent node count | 0301| uint32 | 4 | Write/Read/Notify| No | On read returns node count from all files, on notify sends updated node count after each write to internal storage, when 0 is written server will format internal filesystem |


# Ready-to-use live data service (UUID 0500)
## All chars on notify will send data in 1 second interval
| Characteristic name | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ----| ----| ---| ----| ---- | ---- |----|
| Temperature C, probe 1 | 0504 | float32 | 4  | Read/Notify | No | Read measured temperature from probe 1 |
| Relative humidity %, probe 1 | 0505 | float32 | 4 | Read/Notify | No |Read measured humidity from probe 1|
| Pressure GPa, probe 1 | 0506 | float32 | 4 |Read/Notify |No | Read measured pressure from probe 1 |
| Temperature C, probe 2 | 0507 | float32 | 4 |Read/Notify |No | Read measured temperature from probe 2 |
| Relative humidity %, probe 2 | 0508 | float32 | 4 | Read/Notify | No |Read measured humidity from probe 2 |
| Pressure GPa, probe 2 | 0509 | float32 | 4 | Read/Notify |No  |Read measured pressure from probe 2|
| Velocity m/s, probe 1  | 0510 | float32 | 4 | Read/Notify |No  |Read measured wind velocity from probe 1 |
| Velocity m/s, probe 2 | 0511 | float32 | 4 | Read/Notify |No |Read measured velocity from probe 2 |
| Wbgt index C | 0512 | float32 | 4 |Read/Notify |No |Read measured wbgt index |

# Experimental (will be added in v3.1 firmware update)
# Device Filesystem access service (UUID 0600)
| Characteristic name | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ----| ----| ---| ----| ---- | ---- |----|
| Dir list | 0601 | input(char string) / output(FsItem_t or uint16_t) | input(variable) / output(sizeof(FsItem) or uint16_t)  |  Write / Notify | No |  List all directory items in selected path  |
| Dir delete | 0602 | input( null terminated char string + uint8_t after string end) / output(uint16_t) | input(variable) / output(2) | Write/Notify | No | Delete selected directory |
| File delete  | 0603 | input(null terminated char string) / output(uint16_t) | input(variable) / output(2) | Write/Notify |No | Delete selected file|
| File system space info  | 0604 | FsInfo | sizeof(FsInfo_t) | Read | No | Read File system memory information |
| File read  | 0605 | input(null terminated char string) / output(FsItemReadRequest or MeteoLiveData_t[2]) | input(variable) / output(sizeof(FsItemReadRequest) or MeteoLiveData_t[2]) | Write / Notify | No | Read selected file |


# Device Filesystem access characteristics description
For fs system code descriptions see this https://github.com/pinkcigareti/ekologger-doc/wiki/Filesystem-operation-codes
## Dir list 
Steps to receive directory items:
1. Subscribe to notification
2. Write null terminated char string that represents absolute path. For example, to list all items in root directory items write "/". 
3. Then, server will send all found FsItems, each notification packet will contain one FsItem. 
4. When no more items found or some error happened during scan, server will send fs result code (uint16_t ), indicating that directory scan is complete
## Dir delete
Steps to delete server directory:
1. Subscribe to notification
2. Write null terminated char string that represents absolute path to directory + force delete as uint8_t. Note if selected directory contains any files, client must set force delete to 1 to delete all its content. Then server will send uint16_t as operation result code

## File delete
Steps to delete server file:
1. Subscribe to notification
2. Write null terminated char string that represents absolute path to file. Then server will send uint16_t as operation result code

## File read
Steps to read server file:
1. Subscribe to notification
2. Write null terminated char string that represents absolute path to file. 
3. Server sends FsItemReadRequest struct as notification. This struct contains uint16_t fs operation result code and count of records(MeteoLiveData_t[2]) in file represented as uint32_t. 
4. If fs operation succeed, servers sends all contents of file, each notification packet will contain MeteoLiveData_t[2] struct


# Device settings service (UUID C6A8XXX)
# This service has its own custom UUID (C6A8C6A8-17C7-411D-94DF-5C486558F0F5) apart from Base ECO-E UUID
| Characteristic name | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ----| ----| ---| ----| ---- | ---- |----|
| Logger state | 6024 | bool | 1 |Write / Read / Notify | No |  Enable - disable device data logger  |
| Logger interval | 6025 | uint32_t | 4 |Write / Read / Notify | No | Get / Set device data logger interval in seconds (valid values range from 1 to 86400) |
| Display auto off state  | 6026 | bool | 1 |Write / Read / Notify | No | Enable - disable display auto off timeout behaviour|
| Display auto off interval  | 6027 | uint16_t | 2 | Write / Read / Notify | No | Get / Set display off timeout in seconds (valid values range from 15 to 1800) |
| Display contrast | 6028 | uint8_t | 1 | Write / Read / Notify | No | Get / Set display contrast value (0-255) |


