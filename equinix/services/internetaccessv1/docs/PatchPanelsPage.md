# PatchPanelsPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[PatchPanel]**](PatchPanel.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.patch_panels_page import PatchPanelsPage

# TODO update the JSON string below
json = "{}"
# create an instance of PatchPanelsPage from a JSON string
patch_panels_page_instance = PatchPanelsPage.from_json(json)
# print the JSON string representation of the object
print(PatchPanelsPage.to_json())

# convert the object into a dict
patch_panels_page_dict = patch_panels_page_instance.to_dict()
# create an instance of PatchPanelsPage from a dict
patch_panels_page_from_dict = PatchPanelsPage.from_dict(patch_panels_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


