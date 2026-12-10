# MetroResponse

Metro details

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metro_code** | **str** | Metro code | [optional] 
**metro_description** | **str** | Metro description | [optional] 
**region** | **str** | Region within which the metro is located | [optional] 
**cluster_supported** | **bool** | Whether this metro supports cluster devices | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.metro_response import MetroResponse

# TODO update the JSON string below
json = "{}"
# create an instance of MetroResponse from a JSON string
metro_response_instance = MetroResponse.from_json(json)
# print the JSON string representation of the object
print(MetroResponse.to_json())

# convert the object into a dict
metro_response_dict = metro_response_instance.to_dict()
# create an instance of MetroResponse from a dict
metro_response_from_dict = MetroResponse.from_dict(metro_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


