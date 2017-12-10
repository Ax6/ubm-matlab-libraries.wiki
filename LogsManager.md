LogsManager is a class that handles log files. You will usually need to instantiate this class once.

## Log files hierarchy 
Before introducing this class is important to notice that log files (if they aren't already, which should be the case anyway) must be organised as it follows
```
MAIN_DIRECTORY . 
+-- LocationA_Date1
|   \-- mat
|       +-- Date1_LocationA_Speciality1_Driver1_1.mat
|       +-- Date1_LocationA_Speciality2_Driver1_1.mat
|       \-- Date1_LocationA_Speciality2_Driver1_2.mat
+-- LocationA_Date2
|   \-- mat
...
```

# Usage
```
import LogsManager.*
myLogs = LogsManager();
```
## LogsManager([, MAIN_DIRECTORY])
You can pass `MAIN_DIRECTORY` if you want to set a different log directory. When empty this parameter is internally set to `./Data/log_files/` by default.

## Methods
### .getAcquisition(name)
* `name` - Name of a log file

Returns an instance of [`Acquisition`](Acquistion)