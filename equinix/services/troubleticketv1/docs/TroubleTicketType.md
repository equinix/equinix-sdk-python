# TroubleTicketType


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**category** | **str** | Type of trouble ticket. | 
**code** | **str** | Code of trouble ticket. Use this code while placing Trouble Ticket Order | 
**description** | **str** | Description trouble ticket. | 
**severity** | **str** | Severity of trouble ticket. | 
**additional_details** | [**TroubleTicketTypeAdditionalDetails**](TroubleTicketTypeAdditionalDetails.md) |  | [optional] 

## Example

```python
from equinix.services.troubleticketv1.models.trouble_ticket_type import TroubleTicketType

# TODO update the JSON string below
json = "{}"
# create an instance of TroubleTicketType from a JSON string
trouble_ticket_type_instance = TroubleTicketType.from_json(json)
# print the JSON string representation of the object
print(TroubleTicketType.to_json())

# convert the object into a dict
trouble_ticket_type_dict = trouble_ticket_type_instance.to_dict()
# create an instance of TroubleTicketType from a dict
trouble_ticket_type_from_dict = TroubleTicketType.from_dict(trouble_ticket_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


