# AllowedInterfaceResponse

Response containing allowed interface profiles

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**interface_profiles** | [**List[AllowedInterfaceProfiles]**](AllowedInterfaceProfiles.md) | List of allowed interface profiles | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.allowed_interface_response import AllowedInterfaceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of AllowedInterfaceResponse from a JSON string
allowed_interface_response_instance = AllowedInterfaceResponse.from_json(json)
# print the JSON string representation of the object
print(AllowedInterfaceResponse.to_json())

# convert the object into a dict
allowed_interface_response_dict = allowed_interface_response_instance.to_dict()
# create an instance of AllowedInterfaceResponse from a dict
allowed_interface_response_from_dict = AllowedInterfaceResponse.from_dict(allowed_interface_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


