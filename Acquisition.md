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
At the moment only `.mat` files are supported. This means that even if you specify [`SOURCE_LABVIEW`](/LogsManager#source_labview), a prior conversion should be made from `.tdms` to `.mat`. There are scripts already in place to perform this task, but it's not excluded that they will be implemented in the [`LogsManager`](/LogsManager) handler if there will be a need for this functionality.

Since some files do not specify sampling frequency the default value is set to 100Hz for any [`acquisition`](Acquisition) which is not [`SOURCE_INCA`](/LogsManager#source_inca). Be sure to modify [`Dataset.F_SAMPLING`](/Dataset#f_sampling) if needed.

Inca files have are organized in 'groups'. Each group could have a different sampling frequency. At the moment, only data with the highest sampling frequency is passed to the [`dataset`](/Dataset).

## Acquisition(fileName [, log_source])
* `fileName` - Name of a log file
* `log_source` (Optional) - Specify the type of [`SOURCE`](LogsManager/#source_default). Log source represents the entity which logged the data therefore how they are formatted. By default [`SOURCE_DEFAULT`](LogsManager/#source_default) is used.

If a wrong `fileName` is passed it will result in an error.

## Methods
### .getName()
Returns `fileName`

### .getDataset()
Returns an instance of [`Dataset`](Dataset). The object will contain all data recorded in this acquisition.




