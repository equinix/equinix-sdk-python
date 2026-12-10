# Case

A case is a record of an issue in the system.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Ticket code. See GET /support/v2/tickets/codes for the list of valid ticket codes, and GET /support/v2/tickets/codes/{code}/schema for the required fields for a given ticket code. | 
**description** | **str** | Description of the issue. | 
**primary_id** | **str** | Primary reference identifier. | [optional] 
**secondary_id** | **str** | Secondary reference identifier. | [optional] 
**occurred_date_time** | **datetime** | Date and time the issue occurred. | [optional] 
**customer_reference_id** | **str** | Customer or external reference number. | [optional] 
**attachments** | [**List[Attachment]**](Attachment.md) | Supporting files to attach in the case, such as a picture of a broken device. | [optional] 
**contacts** | [**List[CaseContactsInner]**](CaseContactsInner.md) | List of persons who will be contacted for this case. | [optional] 
**details** | **object** | Additional details or requirements for case resolution. The shape depends on the ticket code — see GET /support/v2/tickets/codes/{code}/schema for the fields applicable to a given code. | [optional] 

## Example

```python
from equinix.services.supportv2.models.case import Case

# TODO update the JSON string below
json = "{}"
# create an instance of Case from a JSON string
case_instance = Case.from_json(json)
# print the JSON string representation of the object
print(Case.to_json())

# convert the object into a dict
case_dict = case_instance.to_dict()
# create an instance of Case from a dict
case_from_dict = Case.from_dict(case_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


