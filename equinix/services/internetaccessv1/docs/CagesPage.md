# CagesPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[Cage]**](Cage.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.cages_page import CagesPage

# TODO update the JSON string below
json = "{}"
# create an instance of CagesPage from a JSON string
cages_page_instance = CagesPage.from_json(json)
# print the JSON string representation of the object
print(CagesPage.to_json())

# convert the object into a dict
cages_page_dict = cages_page_instance.to_dict()
# create an instance of CagesPage from a dict
cages_page_from_dict = CagesPage.from_dict(cages_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


