# AccessPointPortPrice

Port associated with the connection.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **UUID** |  | [optional] 
**physical_port** | [**AccessPointPhysicalPortPrice**](AccessPointPhysicalPortPrice.md) |  | [optional] 
**physical_port_quantity** | **int** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.access_point_port_price import AccessPointPortPrice

# TODO update the JSON string below
json = "{}"
# create an instance of AccessPointPortPrice from a JSON string
access_point_port_price_instance = AccessPointPortPrice.from_json(json)
# print the JSON string representation of the object
print(AccessPointPortPrice.to_json())

# convert the object into a dict
access_point_port_price_dict = access_point_port_price_instance.to_dict()
# create an instance of AccessPointPortPrice from a dict
access_point_port_price_from_dict = AccessPointPortPrice.from_dict(access_point_port_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


