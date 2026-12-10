# TicketCodeDeprecation

Present when `status` is `deprecated`; null otherwise.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sunset_at** | **datetime** | ISO 8601 date-time after which this code will no longer be accepted. | [optional] 
**successor** | **str** | Replacement ticket code, or null if no direct successor exists. | [optional] 

## Example

```python
from equinix.services.supportv2.models.ticket_code_deprecation import TicketCodeDeprecation

# TODO update the JSON string below
json = "{}"
# create an instance of TicketCodeDeprecation from a JSON string
ticket_code_deprecation_instance = TicketCodeDeprecation.from_json(json)
# print the JSON string representation of the object
print(TicketCodeDeprecation.to_json())

# convert the object into a dict
ticket_code_deprecation_dict = ticket_code_deprecation_instance.to_dict()
# create an instance of TicketCodeDeprecation from a dict
ticket_code_deprecation_from_dict = TicketCodeDeprecation.from_dict(ticket_code_deprecation_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


