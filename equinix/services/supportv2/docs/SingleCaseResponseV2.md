# SingleCaseResponseV2


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Unique identifier used to retrieve a case, provided as either the case number or the order number. | [optional] 
**account_number** | **str** | User account number. | [optional] 
**account_name** | **str** | User account name. | [optional] 
**customer_reference_id** | **str** | Additional information for customer to reference. | [optional] 
**channel** | [**SingleCaseResponseV2Channel**](SingleCaseResponseV2Channel.md) |  | [optional] 
**order_id** | **str** | Unique identifier assigned to an order, used to retrieve or reference the case associated with it. | [optional] 
**location** | [**SingleCaseResponseV2Location**](SingleCaseResponseV2Location.md) |  | [optional] 
**status** | [**StatusResponse**](StatusResponse.md) |  | [optional] 
**contacts** | [**List[ContactResponse]**](ContactResponse.md) | List of individuals associated with the case who are contacted regarding it. | [optional] 
**notes** | [**List[SingleCaseResponseV2NotesInner]**](SingleCaseResponseV2NotesInner.md) | Notes added to the case. | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | File(s) attached to the case. e.g. picture of broken device, scanning of a bill or charge, etc... | [optional] 
**email** | [**List[Email]**](Email.md) | Email conversation(s) attached to the case. e.g. email conversation with a technician, email conversation with a customer, etc... | [optional] 
**created_date_time** | **datetime** | A datetime string with format YYYY-MM-DDTHH:mm:ss.sssZ. | [optional] 
**other_details** | [**SingleCaseResponseV2OtherDetails**](SingleCaseResponseV2OtherDetails.md) |  | [optional] 

## Example

```python
from equinix.services.supportv2.models.single_case_response_v2 import SingleCaseResponseV2

# TODO update the JSON string below
json = "{}"
# create an instance of SingleCaseResponseV2 from a JSON string
single_case_response_v2_instance = SingleCaseResponseV2.from_json(json)
# print the JSON string representation of the object
print(SingleCaseResponseV2.to_json())

# convert the object into a dict
single_case_response_v2_dict = single_case_response_v2_instance.to_dict()
# create an instance of SingleCaseResponseV2 from a dict
single_case_response_v2_from_dict = SingleCaseResponseV2.from_dict(single_case_response_v2_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


