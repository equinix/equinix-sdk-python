# ShipmentModifyRequestDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier** | [**InboundShipmentsUpdateAllOfCarrier**](InboundShipmentsUpdateAllOfCarrier.md) |  | [optional] 
**carrier_tracking_numbers** | **List[str]** | Shipment tracking number. | [optional] 
**carrier_name** | **str** | This field should be used to specify carrier name when &#x60;carrier&#x60; is of &#x60;OTHER&#x60;. | [optional] 
**number_of_boxes** | **float** | Number of boxes to be sent.  | [optional] 
**cage_delivery** | **bool** | When set to &#x60;true&#x60;, shipment will be delivered to cage. | [optional] 
**declared_value** | **float** | Declared value of outbound shipment in dollars.  | [optional] 
**declared_value_currency** | [**DeclaredValueCurrency**](DeclaredValueCurrency.md) |  | [optional] 
**require_pickup** | **bool** | When set to &#x60;true&#x60;, Equinix will pick up shipment from your cage. Note that this will incur additional Smarthands fees based on contract rate. | [optional] 
**insure_shipment** | **bool** | When set to &#x60;true&#x60;, Equinix will insure outbound shipment .Note that this will incur additional Smarthands fees based on contract rate. | [optional] 
**shipment_attachment_id** | **str** | Attachment ID of uploaded shipment label. Refer to Attachment API on how to upload documents via API | [optional] 
**shipment_address** | [**ShipmentAddress**](ShipmentAddress.md) |  | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.shipment_modify_request_details import ShipmentModifyRequestDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ShipmentModifyRequestDetails from a JSON string
shipment_modify_request_details_instance = ShipmentModifyRequestDetails.from_json(json)
# print the JSON string representation of the object
print(ShipmentModifyRequestDetails.to_json())

# convert the object into a dict
shipment_modify_request_details_dict = shipment_modify_request_details_instance.to_dict()
# create an instance of ShipmentModifyRequestDetails from a dict
shipment_modify_request_details_from_dict = ShipmentModifyRequestDetails.from_dict(shipment_modify_request_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


