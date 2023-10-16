# **Supported IDs**
## Standart IDs
| Name | ID | Signature (Slave / Master) | Expected type (Slave/ Master) | Description |
|---|---|---|---|---|
| RPC_GET_DEVICE_IDS | 0 | BYTEARRAY_void | uint16_t * 34 / null | Returns Supported Device Ids |
| RPC_GET_DEVICE_ID  | 1 | BYTEARRAY_void | OldDeviceId_t / null | Returns Old Device Id struct |
| RPC_SET_DEVICE_DATE_TIME  | 6 | BOOL_DATETIME | bool / int64_t |Sets Device Date Time  |
| RPC_GET_DEVICE_DATE_TIME | 7 | DATETIME_void | int64_t / null | Returns Device Current Date Time (ms passed since 01.01.2000) |
| RPC_FACTORY_RESET | 8  | void_void | null / null | Resets Device Settings to default state |
| RPC_POWER_OFF | 9 | void_void | null/ null  | Powers off Device |
| RPC_GET_POWER_STATUS | 11 | BYTEARRAY_void | PowerStatus_t / null| Returns Device Power Status struct |
| RPC_DIR_LIST_START  | 12 | BYTEARRAY_BYTEARRAY | FsItem_t or f_result / absolute file path as char string | Start directory listing |
| RPC_DIR_LIST_NEXT_GET | 13 | BYTEARRAY_void | FsItem_t or f_result / null| Returns Next Directory Item in FsItem_t struct if item exists, else returns f_result code |
| RPC_DIR_DELETE  | 14 | UINT16_BYTEARRAY_BOOL | f_result / absolute directory path as char string && force_delete as bool  | Deletes selected directory, returns fs result code |
| RPC_FILE_DELETE | 15 | UINT16_BYTEARRAY | f_result / absolute file path as char string | Deletes selected file, returns fs result code |
| RPC_FS_FREE_SPACE_GET | 16 | BYTEARRAY_void | FsInfo_t / null | Returns FsInfo_t struct
| RPC_FILE_READ_START | 17 | BYTEARRAY_BYTEARRAY | FsItemReadRequest_t / absolute file path as char string | Start file read sequence, return FsItemReadRequest struct |
| RPC_FILE_READ_NEXT | 18 | BYTEARRAY_void | MeteoLiveData_t[2] / null | Returns Next Chunk of file. Each chunk contains MeteoLiveData[2] struct. If no chunks left returns empty BYTEARRAY |
| RPC_FIND_ME | 20 | void_void | null / null | Request Find me procedure|
| RPC_GET_SOFTWARE_INFO | 21 | BYTEARRAY_void | SoftwareInfo_t / null | Returns Software Info struct |
| RPC_GET_MODERN_DEVICE_ID | 22 | BYTEARRAY_void | ModernDeviceId_t / null | Returns Modern Device Id struct |


## Custom IDs

| Name | ID | Signature | Expected type (Slave/ Master)| Description | 
| ---- | ---- | ---- | ---- | ---- |
| RPC_SET_OPERATION_MODE | 2056 | void_UINT8 | null / uint8_t | Sets Meteo Mode on selected probe |
| RPC_GET_OPERATION_MODE | 2057 | UINT8_void | uint8_t / null | Returns Meteo Mode from selected probe |
| RPC_GET_LIVE_DATA | 2058 | BYTEARRAY_void | MeteoLiveData_t / null | Returns Live Data struct from selected probe |
| RPC_GET_BIG_LIVE_DATA  | 2059 | BYTEARRAY_void | MeteoLiveData_t[2] / null | Returns Live Data struct from both probes |
| RPC_GET_SENSOR_PRESENCE | 2060 | UINT8_void | SensorPresence_t / null | Returns Sensor presence struct for selected probe |
| RPC_SET_ALLOW_CHARGING | 2067 | void_BOOL | null / uint8_t | 1 - enables device charging. 0 - disables device charging |
| RPC_SET_ACTIVE_PROBE | 2068 | void_UINT8 |  null / uint8_t | Sets device active probe. 0 - first probe, 1 - second. Other values will return RPC_PARAM0_ERROR in rpc status code |
| RPC_GET_ACTIVE_PROBE | 2069  | UINT8_void | uint8_t / null | Returns selected probe index 
| RPC_SET_DEVICE_SETTINGS | 2090 | void_UINT32 | null / DeviceSettings_t | Sets new device settings 
| RPC_GET_DEVICE_SETTINGS | 2091 | UINT32_void | DeviceSettings_t / null | Returns device settings struct 
| RPC_SAVE_LIVE_DATA | 2092  | UINT16_void | uint16_t / null | Saves Current Live Data struct to internal storage, returns f_result code 
| RPC_GET_DISPLAY_CONTRAST | 2093  | UINT8_void | uint8_t / null | Returns current display contrast (from 0 to 255) 
| RPC_SET_DISPLAY_CONTRAST | 2094  | void_UINT8 | null / uint8_t | Sets new display contrast (from 0 to 255) 
| RPC_GET_FLAGS | 3001  | UINT32_void | MeteoErrorFlags_t / null | Returns MeteoErrorFlags_t struct for selected probe 

