# OperationalUnitPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[OperationalUnit]**](OperationalUnit.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.operational_unit_page import OperationalUnitPage

# TODO update the JSON string below
json = "{}"
# create an instance of OperationalUnitPage from a JSON string
operational_unit_page_instance = OperationalUnitPage.from_json(json)
# print the JSON string representation of the object
print(OperationalUnitPage.to_json())

# convert the object into a dict
operational_unit_page_dict = operational_unit_page_instance.to_dict()
# create an instance of OperationalUnitPage from a dict
operational_unit_page_from_dict = OperationalUnitPage.from_dict(operational_unit_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


