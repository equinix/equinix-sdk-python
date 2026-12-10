# Metro

Metro information

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metro_code** | **str** | Metro code | [optional] 
**metro_description** | **str** | Metro description | [optional] 
**region** | **str** | A region have several metros. | [optional] 
**cluster_supported** | **bool** | Whether this metro supports cluster devices | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.metro import Metro

# TODO update the JSON string below
json = "{}"
# create an instance of Metro from a JSON string
metro_instance = Metro.from_json(json)
# print the JSON string representation of the object
print(Metro.to_json())

# convert the object into a dict
metro_dict = metro_instance.to_dict()
# create an instance of Metro from a dict
metro_from_dict = Metro.from_dict(metro_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


