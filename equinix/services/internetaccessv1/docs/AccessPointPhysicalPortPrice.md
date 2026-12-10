# AccessPointPhysicalPortPrice


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**speed** | **int** | Physical Port speed (Mbps) i.e. 1000, 10000, 100000 | 

## Example

```python
from equinix.services.internetaccessv1.models.access_point_physical_port_price import AccessPointPhysicalPortPrice

# TODO update the JSON string below
json = "{}"
# create an instance of AccessPointPhysicalPortPrice from a JSON string
access_point_physical_port_price_instance = AccessPointPhysicalPortPrice.from_json(json)
# print the JSON string representation of the object
print(AccessPointPhysicalPortPrice.to_json())

# convert the object into a dict
access_point_physical_port_price_dict = access_point_physical_port_price_instance.to_dict()
# create an instance of AccessPointPhysicalPortPrice from a dict
access_point_physical_port_price_from_dict = AccessPointPhysicalPortPrice.from_dict(access_point_physical_port_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


