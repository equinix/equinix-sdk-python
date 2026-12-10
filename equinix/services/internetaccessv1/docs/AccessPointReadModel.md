# AccessPointReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**AccessPointReadModelType**](AccessPointReadModelType.md) |  | 
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**location** | [**LocationReadModel**](LocationReadModel.md) |  | [optional] 
**port** | [**PortReadModel**](PortReadModel.md) |  | [optional] 
**link_protocol** | [**LinkProtocol**](LinkProtocol.md) |  | [optional] 
**virtual_device** | [**VirtualDeviceReadModel**](VirtualDeviceReadModel.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.access_point_read_model import AccessPointReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of AccessPointReadModel from a JSON string
access_point_read_model_instance = AccessPointReadModel.from_json(json)
# print the JSON string representation of the object
print(AccessPointReadModel.to_json())

# convert the object into a dict
access_point_read_model_dict = access_point_read_model_instance.to_dict()
# create an instance of AccessPointReadModel from a dict
access_point_read_model_from_dict = AccessPointReadModel.from_dict(access_point_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


