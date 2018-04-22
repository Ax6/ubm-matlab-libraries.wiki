[`Acquisition`](Acquisition) represents your log file. It is important to distinguish `acquisition` from `dataset`. While `acquisition` is bounded to a single log reading, therefore one log file, a [`Dataset`](Dataset`) object represents the data itself, this means that a dataset might contain multiple readings merged together on the same table.

# Usage
Usually you directly access to [`Acquisition`](Acquisition) objects through [`LogsManager`](LogsManager)
```
acquisition = logsManager.getAcquisition('2017_FSS_Acceleration_Grossi_2');
```
But you can also directly instantiate an object
```
import LogsManager.*
import Acquisition.*

acquisition1 = Acquisition('2017_FSS_Acceleration_Grossi_2');
acquisition2 = Acquisition('20180413-1828(DisagioLambdaCilindro1)', LogsManager.SOURCE_LABVIEW);
```
### Notes about Log Source


## Acquisition(fileName [, log_source])
* `fileName` - Name of a log file
* `log_source` (Optional) - Specify the type of [`SOURCE`](#LogsManager/source_default). Log source represents the entity which logged the data therefore how they are formatted. By default [`SOURCE_DEFAULT`](LogsManager/#source_default) is used.

If a wrong `fileName` is passed it will result in an error.

## Methods
### .getName()
Returns `fileName`

### .getDataset()
Returns an instance of [`Dataset`](Dataset). The object will contain all data recorded in this acquisition.




