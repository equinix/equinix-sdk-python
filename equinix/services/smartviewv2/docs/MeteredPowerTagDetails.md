# MeteredPowerTagDetails

tag details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | tag id | 
**display_name** | **str** | tag display name | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.metered_power_tag_details import MeteredPowerTagDetails

# TODO update the JSON string below
json = "{}"
# create an instance of MeteredPowerTagDetails from a JSON string
metered_power_tag_details_instance = MeteredPowerTagDetails.from_json(json)
# print the JSON string representation of the object
print(MeteredPowerTagDetails.to_json())

# convert the object into a dict
metered_power_tag_details_dict = metered_power_tag_details_instance.to_dict()
# create an instance of MeteredPowerTagDetails from a dict
metered_power_tag_details_from_dict = MeteredPowerTagDetails.from_dict(metered_power_tag_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


