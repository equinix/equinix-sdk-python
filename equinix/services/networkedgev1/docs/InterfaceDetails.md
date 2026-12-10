# InterfaceDetails

Detailed information about an interface

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Name of the interface | [optional] 
**description** | **str** | Description of the interface | [optional] 
**interface_id** | **str** | Interface Id. | [optional] 
**status** | [**InterfaceDetailsStatus**](InterfaceDetailsStatus.md) |  | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.interface_details import InterfaceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of InterfaceDetails from a JSON string
interface_details_instance = InterfaceDetails.from_json(json)
# print the JSON string representation of the object
print(InterfaceDetails.to_json())

# convert the object into a dict
interface_details_dict = interface_details_instance.to_dict()
# create an instance of InterfaceDetails from a dict
interface_details_from_dict = InterfaceDetails.from_dict(interface_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


