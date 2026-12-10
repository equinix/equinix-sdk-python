# SensorReading

Single environmental sensor reading.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sensor_id** | **str** | The sensor identifier. | 
**zone_id** | **str** | The zone where the sensor is placed. | 
**ibx** | **str** | The ibx identifier where the sensor is placed. | 
**humidity** | [**ValueWithUnit**](ValueWithUnit.md) | Sensor reading - humidity | [optional] 
**temperature** | [**ValueWithUnit**](ValueWithUnit.md) | Sensor reading - temperature | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.sensor_reading import SensorReading

# TODO update the JSON string below
json = "{}"
# create an instance of SensorReading from a JSON string
sensor_reading_instance = SensorReading.from_json(json)
# print the JSON string representation of the object
print(SensorReading.to_json())

# convert the object into a dict
sensor_reading_dict = sensor_reading_instance.to_dict()
# create an instance of SensorReading from a dict
sensor_reading_from_dict = SensorReading.from_dict(sensor_reading_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


