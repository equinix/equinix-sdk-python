# TroubleTicketOrderRequestServiceDetails

Use this object to pass all trouble related information.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**incident_date_time** | **datetime** | Date and time of received event (ISO Date)&lt;br&gt; Cannot be in the future.  | 
**problem_code** | [**TroubleTicketOrderRequestServiceDetailsProblemCode**](TroubleTicketOrderRequestServiceDetailsProblemCode.md) |  | 
**service_name** | **str** | Subcategory for managed services. It will be a mandatory field for managed services trouble ticket | [optional] 
**call_from_cage** | **bool** | Allow the technician to call from the cage. | [optional] 
**need_support_from_a_submarine_cable_station_engineer** | **bool** | This flag is only applicable to Submarine Cable IBXs | [optional] 
**additional_details** | **str** | Use this field to enter any information that applies to this trouble ticket request. | [optional] 

## Example

```python
from equinix.services.troubleticketv1.models.trouble_ticket_order_request_service_details import TroubleTicketOrderRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of TroubleTicketOrderRequestServiceDetails from a JSON string
trouble_ticket_order_request_service_details_instance = TroubleTicketOrderRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(TroubleTicketOrderRequestServiceDetails.to_json())

# convert the object into a dict
trouble_ticket_order_request_service_details_dict = trouble_ticket_order_request_service_details_instance.to_dict()
# create an instance of TroubleTicketOrderRequestServiceDetails from a dict
trouble_ticket_order_request_service_details_from_dict = TroubleTicketOrderRequestServiceDetails.from_dict(trouble_ticket_order_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


