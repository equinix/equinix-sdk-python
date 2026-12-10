# TroubleTicketOrderRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_reference_number** | **str** | You may use numbers and text in this field to enter reference information for your records. This will also appear in your reports and details. You may use this information to search for this content on the submitted requests page. | [optional] 
**ibx_location** | [**IbxLocation**](IbxLocation.md) |  | 
**contacts** | [**List[ContactInfo]**](ContactInfo.md) | Use this array to pass ordering contact, notification contacts and technical contact. Ordering contact and notification contact are mandatory.Only one ordering contact, technical contact are allowed. One or more notification contacts are allowed. Ordering and notification contacts are always registered customers with the customer portal | 
**attachments** | [**List[Attachment]**](Attachment.md) | Use this to pass uploaded attachments. Attachments need to be uploaded using the attachments API | [optional] 
**service_details** | [**TroubleTicketOrderRequestServiceDetails**](TroubleTicketOrderRequestServiceDetails.md) |  | 

## Example

```python
from equinix.services.troubleticketv1.models.trouble_ticket_order_request import TroubleTicketOrderRequest

# TODO update the JSON string below
json = "{}"
# create an instance of TroubleTicketOrderRequest from a JSON string
trouble_ticket_order_request_instance = TroubleTicketOrderRequest.from_json(json)
# print the JSON string representation of the object
print(TroubleTicketOrderRequest.to_json())

# convert the object into a dict
trouble_ticket_order_request_dict = trouble_ticket_order_request_instance.to_dict()
# create an instance of TroubleTicketOrderRequest from a dict
trouble_ticket_order_request_from_dict = TroubleTicketOrderRequest.from_dict(trouble_ticket_order_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


