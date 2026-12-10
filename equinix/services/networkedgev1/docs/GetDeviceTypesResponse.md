# GetDeviceTypesResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**PaginationResponse**](PaginationResponse.md) |  | 
**data** | [**List[VirtualDeviceType]**](VirtualDeviceType.md) | Array of available virtual device types | 

## Example

```python
from equinix.services.networkedgev1.models.get_device_types_response import GetDeviceTypesResponse

# TODO update the JSON string below
json = "{}"
# create an instance of GetDeviceTypesResponse from a JSON string
get_device_types_response_instance = GetDeviceTypesResponse.from_json(json)
# print the JSON string representation of the object
print(GetDeviceTypesResponse.to_json())

# convert the object into a dict
get_device_types_response_dict = get_device_types_response_instance.to_dict()
# create an instance of GetDeviceTypesResponse from a dict
get_device_types_response_from_dict = GetDeviceTypesResponse.from_dict(get_device_types_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


