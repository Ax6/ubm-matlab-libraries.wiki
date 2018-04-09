The main purpose of this library is to help anyone that deals with logs acquired during races and tests and to quickly access and manipulate data easily.

# Setup

### Matlab enviroment
It is suggested to set as Run Path your main folder while this library is stored in a subfolder.
The main components of this library are [`LogsManager`](LogsManager), [`Acquisition`](Acquisition) and [`Dataset`](Dataset).

### Data acquisitions directory
On Matlab be sure to add to your path (Folder and Subfolders) the MAIN_DIRECTORY of log files.
By default MAIN_DIRECTORY folder is named _Data_.

For more information refer to [`files hierarchy`](LogsManager#log-files-hierarchy)

### Logs name
All log names have been unified with the same criterion `Date_Location_Speciality_Driver_Attempt` for example `2017_FSG_Skidpad_Pascucci_1` or `2017_Imola_Test_null_1` the keyword `null` is used when the information is unknown.

## Usage example
```matlab
import LogsManager.*

logsManager = LogsManager();
acquisition = logsManager.getAcquisition('2017_FSS_Acceleration_Grossi_2');
data = acquisition.getDataset();

plot(data.getTimeAxis(), data.getSpeed());
```
<img title="Output" src="https://imgur.com/CLHSpX2.png" width="300">
