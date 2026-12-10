# OperationalUnit


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**address** | [**Address**](Address.md) |  | 
**location** | [**OperationalUnitLocation**](OperationalUnitLocation.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.operational_unit import OperationalUnit

# TODO update the JSON string below
json = "{}"
# create an instance of OperationalUnit from a JSON string
operational_unit_instance = OperationalUnit.from_json(json)
# print the JSON string representation of the object
print(OperationalUnit.to_json())

# convert the object into a dict
operational_unit_dict = operational_unit_instance.to_dict()
# create an instance of OperationalUnit from a dict
operational_unit_from_dict = OperationalUnit.from_dict(operational_unit_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


