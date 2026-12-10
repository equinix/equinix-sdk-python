# ShipmentCreateDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier** | [**InboundShipmentsAllOfCarrier**](InboundShipmentsAllOfCarrier.md) |  | 
**carrier_tracking_numbers** | **List[str]** | Shipment tracking number. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60; | 
**carrier_name** | **str** | This field should be used to specify carrier name when &#x60;carrier&#x60; is of &#x60;OTHER&#x60;. | [optional] 
**number_of_boxes** | **float** | Number of boxes to be sent. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60;  | 
**cage_delivery** | **bool** | When set to &#x60;true&#x60;, shipment will be delivered to cage. | [optional] [default to False]
**declared_value** | **float** | Declared value of outbound shipment in dollars. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60; | [optional] 
**declared_value_currency** | [**DeclaredValueCurrency**](DeclaredValueCurrency.md) |  | [optional] 
**require_pickup** | **bool** | When set to &#x60;true&#x60;, Equinix will pick up shipment from your cage. Note that this will incur additional Smarthands fees based on contract rate. | [optional] [default to False]
**insure_shipment** | **bool** | When set to &#x60;true&#x60;, Equinix will insure outbound shipment .Note that this will incur additional Smarthands fees based on contract rate. | [optional] [default to False]
**shipment_label_required** | **bool** | When set to &#x60;true&#x60;, Equinix will print shipment label for your package. Address information for shipment label can be uploaded as an label attachment or as address fields. | [optional] [default to True]
**shipment_attachment_id** | **str** | Attachment ID of uploaded shipment label. Refer to Attachment API on how to upload documents via API | [optional] 
**shipment_address** | [**ShipmentAddress**](ShipmentAddress.md) |  | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.shipment_create_details import ShipmentCreateDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ShipmentCreateDetails from a JSON string
shipment_create_details_instance = ShipmentCreateDetails.from_json(json)
# print the JSON string representation of the object
print(ShipmentCreateDetails.to_json())

# convert the object into a dict
shipment_create_details_dict = shipment_create_details_instance.to_dict()
# create an instance of ShipmentCreateDetails from a dict
shipment_create_details_from_dict = ShipmentCreateDetails.from_dict(shipment_create_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


