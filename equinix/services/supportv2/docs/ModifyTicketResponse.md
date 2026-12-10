# ModifyTicketResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ticket_id** | **str** | Unique identifier used to retrieve a case, provided as either the case number or the order number. | [optional] 
**success** | **bool** | Indicates whether the modification or reply was successful. | [optional] 

## Example

```python
from equinix.services.supportv2.models.modify_ticket_response import ModifyTicketResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ModifyTicketResponse from a JSON string
modify_ticket_response_instance = ModifyTicketResponse.from_json(json)
# print the JSON string representation of the object
print(ModifyTicketResponse.to_json())

# convert the object into a dict
modify_ticket_response_dict = modify_ticket_response_instance.to_dict()
# create an instance of ModifyTicketResponse from a dict
modify_ticket_response_from_dict = ModifyTicketResponse.from_dict(modify_ticket_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


