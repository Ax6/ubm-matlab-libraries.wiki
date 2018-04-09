[`Dataset`](Dataset) is the actual data structure, comprehensive of methods to facilitate data manipulation.

# Usage
Usually you directly access to [`Dataset`](Dataset) objects through [`Acquistion`](Acquistion)
```
dataset = acquisition.getDataset();
```
Instantiating an object is not advisable.

## Dataset(originalData [, vcu_ecu_sync_enable])
* `originalData` - Data table
* `vcu_ecu_sync_enable` - Sync flag for ECU and VCU (by default is disabled)

VCU ECU sync is a critical problem of 2017 log files. Auto sync feature on initialization is disabled by default as it adds computation time and slow down analysis.

## Methods
### .getData([, variable])
* `variable` (Optional) - A string parameter that allows to select a single variable from all the data recorded.

**Example**
```
% Everything is returned
data = dataset.getData();

% Only throttle is returned
throttle = dataset.getData('Throttle');
```

### .getTimeAxis()

### .setStartTime()

### .getStartTime()

### .setEndTime()

### .getEndTime()

### .getOriginalData()

### .getSamplingFrequency()

### .getAccelerometer()

### .getGyroscope()

### .getSpeed()

### .getSteeringAngle()

### .getThrottle()

### .getBrakes()

### .getDampers()

### .getClutch()

