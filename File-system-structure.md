* {year} - last two digits of year
* {day} - two digits of month day
* {month} - two digits of month

* ../ -> root directory
* ../{year} -> this directories contain all files created in the following year. 
* .../{year}/{day}{month}.bin -> this files contain LiveData records. Each record is represented as MeteoLiveData_t[2] array stuct, where first struct is data from first probe and second struct is data from second probe