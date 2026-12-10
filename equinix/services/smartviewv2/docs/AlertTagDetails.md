# AlertTagDetails

tag details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | tag id | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.alert_tag_details import AlertTagDetails

# TODO update the JSON string below
json = "{}"
# create an instance of AlertTagDetails from a JSON string
alert_tag_details_instance = AlertTagDetails.from_json(json)
# print the JSON string representation of the object
print(AlertTagDetails.to_json())

# convert the object into a dict
alert_tag_details_dict = alert_tag_details_instance.to_dict()
# create an instance of AlertTagDetails from a dict
alert_tag_details_from_dict = AlertTagDetails.from_dict(alert_tag_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


