# IbxPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[Ibx]**](Ibx.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.ibx_page import IbxPage

# TODO update the JSON string below
json = "{}"
# create an instance of IbxPage from a JSON string
ibx_page_instance = IbxPage.from_json(json)
# print the JSON string representation of the object
print(IbxPage.to_json())

# convert the object into a dict
ibx_page_dict = ibx_page_instance.to_dict()
# create an instance of IbxPage from a dict
ibx_page_from_dict = IbxPage.from_dict(ibx_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


