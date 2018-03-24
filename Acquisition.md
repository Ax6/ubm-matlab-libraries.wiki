[`Acquisition`](Acquisition) represents your log file. It is important to distinguish `acquisition` from `dataset`. While `acquisition` is bounded to a single log reading, therefore one log file, a [`Dataset`](Dataset`) object represents the data itself, this means that a dataset might contain multiple readings merged together on the same table.

# Usage
Usually you directly access to [`Acquisition`](Acquisition) objects through [`LogsManager`](LogsManager)
```
acquisition = logsManager.getAcquisition('2017_FSS_Acceleration_Grossi_2');
```
But you can also directly instantiate an object
```
import Acquisition.*
acquisition = Acquisition('2017_FSS_Acceleration_Grossi_2');
```

## Acquisition(fileName)
* `fileName` - Name of a log file

If a wrong `fileName` is passed it will result in an error.

## Methods

### .getTimeAxis()

### .setStartTime()

### .getStartTime()

### .setEndTime()

### .getEndTime()

### .getData()
Returns `fileName`

### .getOriginalData()
Returns an instance of [`Dataset`](Dataset). The object will contain all data recorded in this acquisition.

### .getSamplingFrequency()

### .getAccelerometer()

### .getGyroscope()

### .getSpeed()

### .getSteeringAngle()

### .getThrottle()

### .getBrakes()

### .getDampers()

### .getClutch()




