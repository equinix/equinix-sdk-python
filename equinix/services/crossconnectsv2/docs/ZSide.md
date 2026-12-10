# ZSide

Z-Side can be an existing or a new customer without patch panel. For an existing customer, only `patchPanel` and `connectorType` are required. For a new customer or patch panel, `providerName`, `ibx`, and `loaAttachmentId` are required

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**notification_email** | **str** | Z-Side customer will be notified when cross connect is complete via specified email address | [optional] 
**loa_attachment_id** | **str** | Attachment ID of Letter of Authorization (LOA). Refer to Attachment API to upload documents via API. | 
**ibx** | **str** | IBX location code. | 
**provider_name** | **str** | Account name of service provider. | 
**connector_type** | [**ConnectorTypes**](ConnectorTypes.md) |  | 
**patch_panel** | [**PatchPanel**](PatchPanel.md) |  | 
**circuit_id** | **str** | Customer or carrier circuit ID cable reference number for verification purposes. | [optional] 

## Example

```python
from equinix.services.crossconnectsv2.models.z_side import ZSide

# TODO update the JSON string below
json = "{}"
# create an instance of ZSide from a JSON string
z_side_instance = ZSide.from_json(json)
# print the JSON string representation of the object
print(ZSide.to_json())

# convert the object into a dict
z_side_dict = z_side_instance.to_dict()
# create an instance of ZSide from a dict
z_side_from_dict = ZSide.from_dict(z_side_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


