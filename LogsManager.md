LogsManager is a class that handles log files. You will usually need to instantiate this class once.

## Log files hierarchy 
Before introducing this class is important to notice that log files must be organised as it follows.
This structure should be already available on a shared folder, so you don't have to worry too much about this.

```
MAIN_DIRECTORY . 
+-- LocationA_Date1
|   \-- mat
|       +-- Date1_LocationA_Speciality1_Driver1_1.mat
|       +-- Date1_LocationA_Speciality2_Driver1_1.mat
|       \-- Date1_LocationA_Speciality2_Driver1_2.mat
+-- LocationA_Date2
|   \-- mat
|       \-- RandomNameIsSupportedButBetterNotDoThis.mat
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
### .getAcquisition(name [, log_source])
* `name` - Name of a log file
* `log_source` (Optional) - Specify the type of [`SOURCE`](#source_default). Log source represents the entity which logged the data therefore how they are formatted. By default [`SOURCE_DEFAULT`](#source_default) is used.

Returns an instance of [`Acquisition`](Acquisition)

**Example**
```
import LogsManager.*
myLogs = LogsManager();

raceAcquisition = myLogs.getAcquisition('2017_FSI_Autocross_Scatigna_1');
incaAcquisition = myLogs.getAcquisition('prova_01', LogsManager.SOURCE_INCA);
```

### .getMergedDataset()
Returns an instance of [`Dataset`](Dataset). The object will contain all data that have been selected combining the set methods.
This method is useful if you need to handle with a single dataset multiple acquisitions data.

### .getSelectedLogNames()
Returns a cell array of log names that have been selected combining the set methods.
If you need to access acquisitions separately but you still want to make a selection, you can cycle through this cell array and call the [`.getAcquisition`](#getacquisitionname) method.

### .setDates(dates)
### .setLocations(locations)
### .setSpecialities(specialities)
### .setDrivers(drivers)
### .setAttempts(attempts)
* `dates|locations|specialities|drivers|attempts` - A cell array that specifies one or more `dates|locations|specialities|drivers|attempts` to be selected, if not set all `dates|locations|specialities|drivers|attempts` available will be selected.

### .setVariables(variables)
* `variables` - A cell array that specifies the data to be selected when merging datasets. If not set all data available will be selected. Using this method can be useful to speed up your code in those cases where large amount of data have to be merged.

### .getRandomAcquisition()
Returns an instance of [`Acquisition`](Acquisition) of a random log file. Names are internally randomised, it is possible to cycle through all N log files by calling this method N times.

## Attributes

### SOURCE_DEFAULT
Log source type to indicate file format acquired during races and tests.

More on sources [here](/Acquisition#notes-about-log-source)

### SOURCE_INCA
Log source type to indicate file format acquired through Inca Software.

More on sources [here](/Acquisition#notes-about-log-source)

### SOURCE_LABVIEW
Log source type to indicate file format acquired through LabView Software.

More on sources [here](/Acquisition#notes-about-log-source)