# CreateCrossConnect

Create Cross Connect interface

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connection_service** | **str** | Connection service type. For applicable values, use the Equinix Customer Portal - Lookup - Get Patch Panel Details API request. | 
**media_type** | **str** | Media type. For applicable values, use the Equinix Customer Portal - Lookup - Get Patch Panel Details API request. | 
**protocol_type** | **str** | Connection protocol. For applicable values, use the Equinix Customer Portal - Lookup - Get Patch Panel Details API request. | 
**a_side** | [**CreatePatchPanelPort**](CreatePatchPanelPort.md) |  | [optional] 
**z_side** | [**CreatePatchPanelPort**](CreatePatchPanelPort.md) |  | 

## Example

```python
from equinix.services.diloav1.models.create_cross_connect import CreateCrossConnect

# TODO update the JSON string below
json = "{}"
# create an instance of CreateCrossConnect from a JSON string
create_cross_connect_instance = CreateCrossConnect.from_json(json)
# print the JSON string representation of the object
print(CreateCrossConnect.to_json())

# convert the object into a dict
create_cross_connect_dict = create_cross_connect_instance.to_dict()
# create an instance of CreateCrossConnect from a dict
create_cross_connect_from_dict = CreateCrossConnect.from_dict(create_cross_connect_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


