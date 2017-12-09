The main purpose of this library is to help anyone that deals with logs acquired during races and tests and to quickly access and manipulate data easily.

## Matlab enviroment
It is suggested to set as Run Path your main folder while this library is stored in a subfolder.
The main components of this library are LogsManager, Acquisition and Dataset.

## Example
```matlab
import LogsManager.*

logsManager = LogsManager();
acquisition = logsManager.getAcquisition('2017_FSS_Acceleration_Grossi_2');
data = acquisition.getDataset();

plot(data.getTimeAxis(), data.getSpeed());
```
<img title="Output" src="https://imgur.com/CLHSpX2.png" width="300">