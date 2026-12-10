# ColoAccessPoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**port** | [**Port**](Port.md) |  | 
**link_protocol** | [**PortLinkProtocol**](PortLinkProtocol.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.colo_access_point import ColoAccessPoint

# TODO update the JSON string below
json = "{}"
# create an instance of ColoAccessPoint from a JSON string
colo_access_point_instance = ColoAccessPoint.from_json(json)
# print the JSON string representation of the object
print(ColoAccessPoint.to_json())

# convert the object into a dict
colo_access_point_dict = colo_access_point_instance.to_dict()
# create an instance of ColoAccessPoint from a dict
colo_access_point_from_dict = ColoAccessPoint.from_dict(colo_access_point_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


