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
| Live Data save | 0x0203| any | variable | Write | No | Saves current MeteoLiveData_t[2] struct to internal storage | 

# Device persistent data access service (UUID 0x0300)

| Characteristic name  | UUID | Type | Size in bytes | IO specifiers | Authentication needed | Description |
| ---- | ---- |----| ---- | ---- | ---- | ---- |
| Persistent node count | 0x0301| uint32 | 4 | Read/Notify| No | On Read returns node count from all files, on notify sends updated node count after each write to internal storage |
| Current node read | 0x0203| any | variable | Write | No | Saves current MeteoLiveData_t[2] struct to internal storage | 

