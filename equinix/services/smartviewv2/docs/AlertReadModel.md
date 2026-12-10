# AlertReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | database ID | [optional] 
**alert_uid** | **str** | alert unique ID | [optional] 
**trace_uid** | **str** | alert trace unique ID related to status change | [optional] 
**asset_tag_uid** | **str** | asset tag point unique id | [optional] 
**asset_tag_display_name** | **str** | asset tag point display name | [optional] 
**status** | [**AlertReadModelStatus**](AlertReadModelStatus.md) |  | [optional] 
**value** | [**ValueReadModel**](ValueReadModel.md) |  | [optional] 
**asset** | [**AssetReadModel**](AssetReadModel.md) |  | [optional] 
**configuration** | [**ConfigurationReadModel**](ConfigurationReadModel.md) |  | [optional] 
**active_processing** | [**ProcessingTimeReadModel**](ProcessingTimeReadModel.md) |  | [optional] 
**inactive_processing** | [**ProcessingTimeReadModel**](ProcessingTimeReadModel.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alert_read_model import AlertReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of AlertReadModel from a JSON string
alert_read_model_instance = AlertReadModel.from_json(json)
# print the JSON string representation of the object
print(AlertReadModel.to_json())

# convert the object into a dict
alert_read_model_dict = alert_read_model_instance.to_dict()
# create an instance of AlertReadModel from a dict
alert_read_model_from_dict = AlertReadModel.from_dict(alert_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


