# GetTroubleTicketType200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**trouble_ticket_types** | [**List[TroubleTicketType]**](TroubleTicketType.md) |  | [optional] 

## Example

```python
from equinix.services.troubleticketv1.models.get_trouble_ticket_type200_response import GetTroubleTicketType200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTroubleTicketType200Response from a JSON string
get_trouble_ticket_type200_response_instance = GetTroubleTicketType200Response.from_json(json)
# print the JSON string representation of the object
print(GetTroubleTicketType200Response.to_json())

# convert the object into a dict
get_trouble_ticket_type200_response_dict = get_trouble_ticket_type200_response_instance.to_dict()
# create an instance of GetTroubleTicketType200Response from a dict
get_trouble_ticket_type200_response_from_dict = GetTroubleTicketType200Response.from_dict(get_trouble_ticket_type200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


