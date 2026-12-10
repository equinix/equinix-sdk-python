# TicketCode


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Unique ticket code identifier (e.g. \&quot;0301-0000\&quot;). | [optional] 
**classification** | **str** | Hierarchical classification in the format &#x60;&lt;Category&gt;-&lt;Sub-Category&gt;-&lt;Issue Type&gt;&#x60;. | [optional] 
**description** | **str** | Human-readable description of the support ticket type. | [optional] 
**status** | [**TicketCodeStatus**](TicketCodeStatus.md) |  | [optional] 
**deprecation** | [**TicketCodeDeprecation**](TicketCodeDeprecation.md) |  | [optional] 

## Example

```python
from equinix.services.supportv2.models.ticket_code import TicketCode

# TODO update the JSON string below
json = "{}"
# create an instance of TicketCode from a JSON string
ticket_code_instance = TicketCode.from_json(json)
# print the JSON string representation of the object
print(TicketCode.to_json())

# convert the object into a dict
ticket_code_dict = ticket_code_instance.to_dict()
# create an instance of TicketCode from a dict
ticket_code_from_dict = TicketCode.from_dict(ticket_code_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


