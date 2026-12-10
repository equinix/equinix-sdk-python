# ZSideWithLOA


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**loa_attachment_id** | **str** | Attachment ID of Letter of Authorization (LOA). Refer to Attachment API to upload documents via API. | 
**ibx** | **str** | IBX location code. | 
**provider_name** | **str** | Account name of service provider. | 

## Example

```python
from equinix.services.crossconnectsv2.models.z_side_with_loa import ZSideWithLOA

# TODO update the JSON string below
json = "{}"
# create an instance of ZSideWithLOA from a JSON string
z_side_with_loa_instance = ZSideWithLOA.from_json(json)
# print the JSON string representation of the object
print(ZSideWithLOA.to_json())

# convert the object into a dict
z_side_with_loa_dict = z_side_with_loa_instance.to_dict()
# create an instance of ZSideWithLOA from a dict
z_side_with_loa_from_dict = ZSideWithLOA.from_dict(z_side_with_loa_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


