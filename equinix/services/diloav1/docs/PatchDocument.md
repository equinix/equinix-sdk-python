# PatchDocument

A JSONPatch document as defined by RFC 6902

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | [**PatchDocumentOp**](PatchDocumentOp.md) |  | 
**path** | [**PatchDocumentPath**](PatchDocumentPath.md) |  | 
**value** | **object** | The value to be used within the operations. | [optional] 
**var_from** | **str** | A string containing a JSON Pointer value. | [optional] 

## Example

```python
from equinix.services.diloav1.models.patch_document import PatchDocument

# TODO update the JSON string below
json = "{}"
# create an instance of PatchDocument from a JSON string
patch_document_instance = PatchDocument.from_json(json)
# print the JSON string representation of the object
print(PatchDocument.to_json())

# convert the object into a dict
patch_document_dict = patch_document_instance.to_dict()
# create an instance of PatchDocument from a dict
patch_document_from_dict = PatchDocument.from_dict(patch_document_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


