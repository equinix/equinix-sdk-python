# AllowedInterfaceProfiles

Details of an allowed interface profile

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **float** | Allowed interface count | [optional] 
**interfaces** | [**List[InterfaceDetails]**](InterfaceDetails.md) | List of interfaces in this profile | [optional] 
**default** | **bool** | Whether this will be the default interface count if you do not provide a number. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.allowed_interface_profiles import AllowedInterfaceProfiles

# TODO update the JSON string below
json = "{}"
# create an instance of AllowedInterfaceProfiles from a JSON string
allowed_interface_profiles_instance = AllowedInterfaceProfiles.from_json(json)
# print the JSON string representation of the object
print(AllowedInterfaceProfiles.to_json())

# convert the object into a dict
allowed_interface_profiles_dict = allowed_interface_profiles_instance.to_dict()
# create an instance of AllowedInterfaceProfiles from a dict
allowed_interface_profiles_from_dict = AllowedInterfaceProfiles.from_dict(allowed_interface_profiles_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


