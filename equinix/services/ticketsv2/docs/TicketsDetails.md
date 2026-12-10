# TicketsDetails

List of additional details or requirements to support ticket resolution, depending on the trouble category you are facing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**call_from_cage** | **bool** | Requirement for the IBX technician to call the technical contact from the cage. If true, IBX technician will call the technical contact from the cage. | [optional] [default to False]
**availability** | [**COMMONREQUESTCODE00000008Availability**](COMMONREQUESTCODE00000008Availability.md) |  | [optional] [default to COMMONREQUESTCODE00000008Availability.ANYTIME]
**timezone** | [**TIMEZONELIST**](TIMEZONELIST.md) |  | [optional] 
**submarine_engineer_required** | **bool** | Requirement for submarine cable station engineering support. | [optional] [default to False]
**purchase_order_number** | **str** | Purchase order number | [optional] 
**invoice_id** | **str** | Invoice number / Identifier | [optional] 
**payment_id** | **str** | Payment number / Identifier | [optional] 

## Example

```python
from equinix.services.ticketsv2.models.tickets_details import TicketsDetails

# TODO update the JSON string below
json = "{}"
# create an instance of TicketsDetails from a JSON string
tickets_details_instance = TicketsDetails.from_json(json)
# print the JSON string representation of the object
print(TicketsDetails.to_json())

# convert the object into a dict
tickets_details_dict = tickets_details_instance.to_dict()
# create an instance of TicketsDetails from a dict
tickets_details_from_dict = TicketsDetails.from_dict(tickets_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


