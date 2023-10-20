Base UUID for ekologger devices is 0000xxxx-10ae-4c36-9a27-96bcd4c7f835, where xxxx is service or characteristic uuid

# **Services**
## Standart Bluetooth low energy services
| Name | UUID | 
|---|---|
| Device Information Service | 180A |
| Service Changed Characteristic | 2A05 |
## Custom Services
# Device ID and state service (UUID 0100)
| Characteristic name  | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Device Id  | 0101 | OldDeviceId_t | sizeof(OldDeviceId_t) | Read | No | Returns OldDeviceId_t struct |
| Software Info | 0102 | SoftwareInfo_t | sizeof(SoftwareInfo_t) | Read | No | Returns SoftwareInfo struct 
| Power Status   | 0104 | PowerStatus_t | sizeof(PowerStatus_t) | Read/Notify | No | On read Returns PowerStatus struct / on notify sends PowerStatus struct with 2 seconds interval
| Date Time | 0105  | int64_t | 8 | Read/Notify/Write | No | On read will return current device date time in ms passed since 01.01.2000. On write sets device date time to written value. On notify sends device date time in 1 second interval |
| Device Workmode | 0106 | DeviceSettings_t | 4 | Read/Write | No | Set/Read current Device Settings struct |
| Find Me         | 0107 | any | variable | Write | No | Request Device Find me procedure |

# Device data access and control service (UUID 0200)

| Characteristic name  | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Live Data Ready | 0201 | uint8 | 1 | Read | No |Returns 1 if Live Data is ready, otherwise returns 0
| Live Data | 0202| MeteoLiveData_t | 162 | Read | No | Returns MeteoLiveData_t[2] struct |
| Live Data save | 0203| any | variable | Write | No | On write saves current MeteoLiveData_t[2] struct to internal storage | 

# Device persistent data access service (UUID 0300)

| Characteristic name  | UUID | Type In/Out | Size in bytes In/Out | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Persistent node count | 0301| uint32 | 4 | Read/Notify| No | On read returns node count from all files, on notify sends updated node count after each write to internal storage |
| Current node read | 0303| int64_t / MeteoLiveData_t[2] | 8 / 162 | Write/Notify | No | Receives ts of file in ms passed since 2000.01.01, returns all contents of file, each packet will contain one MeteoLiveData[2] struct
| Current node delete | 0304 | int64_t / null | 8 / 0 | Write | No | Deletes selected file from timestamp (ms passed since 2000.01.01)
| Nodes Date          | 0306  | any / nodes_date_info_t | variable / sizeof(nodes_date_info) | Write/Notify | No | On Write, send notification packets, each packet containig nodes_date_info_t for presented file, in the end will send empy node_date_info_t (each field is 0) 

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


