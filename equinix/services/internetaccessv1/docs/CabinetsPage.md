# CabinetsPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[Cabinet]**](Cabinet.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.cabinets_page import CabinetsPage

# TODO update the JSON string below
json = "{}"
# create an instance of CabinetsPage from a JSON string
cabinets_page_instance = CabinetsPage.from_json(json)
# print the JSON string representation of the object
print(CabinetsPage.to_json())

# convert the object into a dict
cabinets_page_dict = cabinets_page_instance.to_dict()
# create an instance of CabinetsPage from a dict
cabinets_page_from_dict = CabinetsPage.from_dict(cabinets_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


