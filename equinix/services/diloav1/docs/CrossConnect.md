# CrossConnect

Cross Connect interface

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connection_service** | **str** | Connection service type. For applicable values, use the Equinix Customer Portal - Lookup - Get Patch Panel Details API request. | 
**media_type** | **str** | Media type. For applicable values, use the Equinix Customer Portal - Lookup - Get Patch Panel Details API request. | 
**protocol_type** | **str** | Connection protocol. For applicable values, use the Equinix Customer Portal - Lookup - Get Patch Panel Details API request. | 
**a_side** | [**PatchPanelPort**](PatchPanelPort.md) |  | [optional] 
**z_side** | [**PatchPanelPort**](PatchPanelPort.md) |  | 

## Example

```python
from equinix.services.diloav1.models.cross_connect import CrossConnect

# TODO update the JSON string below
json = "{}"
# create an instance of CrossConnect from a JSON string
cross_connect_instance = CrossConnect.from_json(json)
# print the JSON string representation of the object
print(CrossConnect.to_json())

# convert the object into a dict
cross_connect_dict = cross_connect_instance.to_dict()
# create an instance of CrossConnect from a dict
cross_connect_from_dict = CrossConnect.from_dict(cross_connect_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


