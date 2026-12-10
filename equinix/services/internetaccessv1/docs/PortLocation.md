# PortLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metro_code** | **str** | Metro code  | [optional] 
**ibx** | **str** | IBX code  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.port_location import PortLocation

# TODO update the JSON string below
json = "{}"
# create an instance of PortLocation from a JSON string
port_location_instance = PortLocation.from_json(json)
# print the JSON string representation of the object
print(PortLocation.to_json())

# convert the object into a dict
port_location_dict = port_location_instance.to_dict()
# create an instance of PortLocation from a dict
port_location_from_dict = PortLocation.from_dict(port_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


