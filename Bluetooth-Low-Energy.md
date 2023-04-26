# **Services**

# Device ID and state service (UUID 0x0100)
| Characteristic name  | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Device Id  | 0x0101 | OldDeviceId_t | sizeof(OldDeviceId_t) | Read | No | Returns OldDeviceId_t struct |
| Software Info | 0x0102 | SoftwareInfo_t | sizeof(SoftwareInfo_t) | Read | No | Returns SoftwareInfo struct 
| Power Status   | 0x0103 | PowerStatus_t | sizeof(PowerStatus_t) | Read/Notify | No | On read Returns PowerStatus struct / on notify sends PowerStatus struct with 2 seconds interval

# Device data access and control service (UUID 0x0200)

| Characteristic name  | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Live Data | 0x0202| MeteoLiveData_t | sizeof(MeteoLiveData_t) * 2 | Read | No | Returns MeteoLiveData_t[2] struct |
| Live Data save | 0x0203| any | variable | Write | No | On write saves current MeteoLiveData_t[2] struct to internal storage | 

# Device persistent data access service (UUID 0x0300)

| Characteristic name  | UUID | Type In/Out | Size in bytes In/Out | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Persistent node count | 0x0301| uint32 | 4 | Read/Notify| No | On read returns node count from all files, on notify sends updated node count after each write to internal storage |
| Current node read | 0x0303| int64_t / MeteoLiveData_t[2] | 8 / sizeof(MeteoLiveData[2]) | Write/Notify | No | Receives ts of file in ms passed since 2000.01.01, returns all contents of file, each packet will contain one MeteoLiveData[2] struct
| Current node delete | 0x0304 | int64_t / null | 8 / 0 | Write | No | Deletes selected file from timestamp (ms passed since 2000.01.01)
| Nodes Date          | 0x0306  | any / nodes_date_info | variable / sizeof(nodes_date_info) | Write/Notify | No | On Write returns nodes_date_info for all files on internal storage

# Ready-to-use live data service (UUID 0x0500)
## All chars on notify will send data in 1 second interval
| Characteristic name | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ----| ----| ---| ----| ---- | ---- |----|
| Temperature C, probe 1 | 0x0504 | float32 | 4  |Read/Notify |No |Read measured temperature from probe 1 |
| Relative humidity %, probe 1 | 0x0505 | float32 | 4 |Read/Notify |No |Read measured humidity from probe 1|
| Pressure GPa, probe 1 | 0x0506 | float32 | 4 |Read/Notify |No |Read measured pressure from probe 1 |
| Temperature C, probe 2 | 0x0507 | float32 | 4 |Read/Notify |No |Read measured temperature from probe 2 |
| Relative humidity %, probe 2 | 0x0508 | float32 | 4 |Read/Notify  |No |Read measured humidity from probe 2 |
| Pressure GPa, probe 2 | 0x0509 | float32 | 4  |Read/Notify |No  |Read measured pressure from probe 2|
| Velocity m/s, probe 1  | 0x0510 | float32 | 4 |Read/Notify |No  |Read measured wind velocity from probe 1 |
| Velocity m/s, probe 2 | 0x0511 | float32 | 4  |Read/Notify |No |Read measured velocity from probe 2 |
| Wbgt index C | 0x0512 | float32 | 4 |Read/Notify |No |Read measured wbgt index |




