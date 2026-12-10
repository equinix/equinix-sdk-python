# TroubleTicketResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_number** | **str** | Order Number | [optional] 

## Example

```python
from equinix.services.troubleticketv1.models.trouble_ticket_response import TroubleTicketResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TroubleTicketResponse from a JSON string
trouble_ticket_response_instance = TroubleTicketResponse.from_json(json)
# print the JSON string representation of the object
print(TroubleTicketResponse.to_json())

# convert the object into a dict
trouble_ticket_response_dict = trouble_ticket_response_instance.to_dict()
# create an instance of TroubleTicketResponse from a dict
trouble_ticket_response_from_dict = TroubleTicketResponse.from_dict(trouble_ticket_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


