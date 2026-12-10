# PermissibleLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | [**IbxDetailForLocationsEndpoint**](IbxDetailForLocationsEndpoint.md) |  | [optional] 
**cages** | **List[str]** |  | [optional] 

## Example

```python
from equinix.services.orderhistoryv1.models.permissible_location import PermissibleLocation

# TODO update the JSON string below
json = "{}"
# create an instance of PermissibleLocation from a JSON string
permissible_location_instance = PermissibleLocation.from_json(json)
# print the JSON string representation of the object
print(PermissibleLocation.to_json())

# convert the object into a dict
permissible_location_dict = permissible_location_instance.to_dict()
# create an instance of PermissibleLocation from a dict
permissible_location_from_dict = PermissibleLocation.from_dict(permissible_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


