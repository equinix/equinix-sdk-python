# OutboundServiceDetailShipmentDetailsShipToAddress


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**address** | **str** |  | 
**city** | **str** |  | 
**state** | **str** |  | 
**country** | **str** |  | 
**zip_code** | **str** |  | 
**phone_number** | **str** |  | 
**carrier_account_number** | **str** |  | 

## Example

```python
from equinix.services.shipmentsv1.models.outbound_service_detail_shipment_details_ship_to_address import OutboundServiceDetailShipmentDetailsShipToAddress

# TODO update the JSON string below
json = "{}"
# create an instance of OutboundServiceDetailShipmentDetailsShipToAddress from a JSON string
outbound_service_detail_shipment_details_ship_to_address_instance = OutboundServiceDetailShipmentDetailsShipToAddress.from_json(json)
# print the JSON string representation of the object
print(OutboundServiceDetailShipmentDetailsShipToAddress.to_json())

# convert the object into a dict
outbound_service_detail_shipment_details_ship_to_address_dict = outbound_service_detail_shipment_details_ship_to_address_instance.to_dict()
# create an instance of OutboundServiceDetailShipmentDetailsShipToAddress from a dict
outbound_service_detail_shipment_details_ship_to_address_from_dict = OutboundServiceDetailShipmentDetailsShipToAddress.from_dict(outbound_service_detail_shipment_details_ship_to_address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


