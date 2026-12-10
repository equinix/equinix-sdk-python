# OutboundShipments


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier_tracking_numbers** | **List[str]** | Shipment tracking number. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60; | [optional] 
**carrier_name** | **str** | This field should be used to specify carrier name when &#x60;carrier&#x60; is of &#x60;OTHER&#x60;. | [optional] 
**number_of_boxes** | **float** | Number of boxes to be sent. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60;  | [optional] 
**declared_value** | **float** | Declared value of outbound shipment in dollars. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60; | [optional] 
**carrier** | [**InboundShipmentsAllOfCarrier**](InboundShipmentsAllOfCarrier.md) |  | [optional] 
**declared_value_currency** | [**DeclaredValueCurrency**](DeclaredValueCurrency.md) |  | [optional] 
**require_pickup** | **bool** | When set to &#x60;true&#x60;, Equinix will pick up shipment from your cage. Note that this will incur additional Smarthands fees based on contract rate. | [optional] [default to False]
**insure_shipment** | **bool** | When set to &#x60;true&#x60;, Equinix will insure outbound shipment .Note that this will incur additional Smarthands fees based on contract rate. | [optional] [default to False]
**shipment_label_required** | **bool** | When set to &#x60;true&#x60;, Equinix will print shipment label for your package. Address information for shipment label can be uploaded as an label attachment or as address fields. | [optional] [default to True]
**shipment_attachment_id** | **str** | Attachment ID of uploaded shipment label. Refer to Attachment API on how to upload documents via API | [optional] 
**shipment_address** | [**ShipmentAddress**](ShipmentAddress.md) |  | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.outbound_shipments import OutboundShipments

# TODO update the JSON string below
json = "{}"
# create an instance of OutboundShipments from a JSON string
outbound_shipments_instance = OutboundShipments.from_json(json)
# print the JSON string representation of the object
print(OutboundShipments.to_json())

# convert the object into a dict
outbound_shipments_dict = outbound_shipments_instance.to_dict()
# create an instance of OutboundShipments from a dict
outbound_shipments_from_dict = OutboundShipments.from_dict(outbound_shipments_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


