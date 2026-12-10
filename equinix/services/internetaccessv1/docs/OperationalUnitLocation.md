# OperationalUnitLocation


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** |  | 
**metro_code** | **str** |  | 

## Example

```python
from equinix.services.internetaccessv1.models.operational_unit_location import OperationalUnitLocation

# TODO update the JSON string below
json = "{}"
# create an instance of OperationalUnitLocation from a JSON string
operational_unit_location_instance = OperationalUnitLocation.from_json(json)
# print the JSON string representation of the object
print(OperationalUnitLocation.to_json())

# convert the object into a dict
operational_unit_location_dict = operational_unit_location_instance.to_dict()
# create an instance of OperationalUnitLocation from a dict
operational_unit_location_from_dict = OperationalUnitLocation.from_dict(operational_unit_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


