# SensorReadingsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[SensorReading]**](SensorReading.md) | List of data objects | 
**pagination** | [**Pagination**](Pagination.md) |  | 

## Example

```python
from equinix.services.smartviewv2.models.sensor_readings_response import SensorReadingsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SensorReadingsResponse from a JSON string
sensor_readings_response_instance = SensorReadingsResponse.from_json(json)
# print the JSON string representation of the object
print(SensorReadingsResponse.to_json())

# convert the object into a dict
sensor_readings_response_dict = sensor_readings_response_instance.to_dict()
# create an instance of SensorReadingsResponse from a dict
sensor_readings_response_from_dict = SensorReadingsResponse.from_dict(sensor_readings_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


