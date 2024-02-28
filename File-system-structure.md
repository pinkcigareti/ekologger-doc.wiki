
{probe_directory} - This directory is created when current livedata or data statistics is written to internal storage. Depends on number of connected probes and their type. For example if device had THPV and THP probes connected directory name will be "1ChTHPV+2ChTHP".

{data_type} - Can be either "stats" or "data". "data" - contains files with measured livedata. "stats" - contains files with data statistics for specific period. 

{data_filename} - "{year}.{month}.{day}.bin"


{stats_filename} - "{yearStart}.{monthStart}.{dayStart}.{hourStart}.{minStart}.{secStart}-{yearEnd}.{monthEnd}.{dayEnd}.{hourEnd}.{minEnd}.{secEnd}"


listing.dat - text file, contains all file or directory names in current directory



* ./ -> root directory
* ../{probe_directory}
* .../data
* ..../{data_filename} 
* .../stats
* ..../{stats_filename} 