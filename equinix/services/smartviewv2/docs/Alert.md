# Alert

message data

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**stream_id** | **str** | unique message id | 
**ibx** | **str** | ibx | 
**region** | **str** | region | [optional] 
**id** | **str** | id | [optional] 
**type** | **str** | type | [optional] 
**type_id** | **str** | type id | [optional] 
**conditional** | **str** | conditional | [optional] 
**event_type** | **str** | event type | [optional] 
**heartbeat** | **bool** | heartbeat | [optional] 
**asset** | [**AlertAssetDetails**](AlertAssetDetails.md) |  | 
**tag** | [**AlertTagDetails**](AlertTagDetails.md) |  | 
**threshold** | [**AlertThresholdDetails**](AlertThresholdDetails.md) |  | 
**triggered_time** | **str** | alert triggered time | [optional] 
**data_quality** | **str** | data quality - Good | Bad | Uncertain | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alert import Alert

# TODO update the JSON string below
json = "{}"
# create an instance of Alert from a JSON string
alert_instance = Alert.from_json(json)
# print the JSON string representation of the object
print(Alert.to_json())

# convert the object into a dict
alert_dict = alert_instance.to_dict()
# create an instance of Alert from a dict
alert_from_dict = Alert.from_dict(alert_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


