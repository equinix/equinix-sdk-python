# WorkvisitCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **str** | Description of the Work Visit | [optional] 
**customer_reference_id** | **str** | Customer Reference Number / External Reference Number | [optional] 
**purchase_order** | [**PurchaseOrder**](PurchaseOrder.md) |  | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the Work visit. To learn about including attachments in your request, see POST Attachments API. | [optional] 
**contacts** | [**List[WorkvisitCreateContactsInner]**](WorkvisitCreateContactsInner.md) | The ordering user is the default Technical and Notification contacts. If you would like to provide a different Technical contact and/or additional Notification contacts, specify the Technical contact and Notification contact(s) details. There can only be 1 Technical contact (registered user or not), but there can be more than 1 Notification contacts (registered users). | [optional] 
**details** | [**WorkvisitCreateDetails**](WorkvisitCreateDetails.md) |  | 

## Example

```python
from equinix.services.workvisitsv2.models.workvisit_create import WorkvisitCreate

# TODO update the JSON string below
json = "{}"
# create an instance of WorkvisitCreate from a JSON string
workvisit_create_instance = WorkvisitCreate.from_json(json)
# print the JSON string representation of the object
print(WorkvisitCreate.to_json())

# convert the object into a dict
workvisit_create_dict = workvisit_create_instance.to_dict()
# create an instance of WorkvisitCreate from a dict
workvisit_create_from_dict = WorkvisitCreate.from_dict(workvisit_create_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


