# InboundShipments


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**carrier_name** | **str** | This field should be used to specify carrier name when &#x60;carrier&#x60; is of &#x60;OTHER&#x60; | [optional] 
**number_of_boxes** | **float** | Number of boxes to be received. | [optional] 
**carrier** | [**InboundShipmentsAllOfCarrier**](InboundShipmentsAllOfCarrier.md) |  | [optional] 
**carrier_tracking_numbers** | **List[str]** | Shipment tracking number. This field is optional when carrier is of &#x60;CUSTOMER_CARRIER&#x60; | [optional] 
**cage_delivery** | **bool** | When set to &#x60;true&#x60;, shipment will be delivered to cage. | [optional] [default to False]

## Example

```python
from equinix.services.shipmentsv2.models.inbound_shipments import InboundShipments

# TODO update the JSON string below
json = "{}"
# create an instance of InboundShipments from a JSON string
inbound_shipments_instance = InboundShipments.from_json(json)
# print the JSON string representation of the object
print(InboundShipments.to_json())

# convert the object into a dict
inbound_shipments_dict = inbound_shipments_instance.to_dict()
# create an instance of InboundShipments from a dict
inbound_shipments_from_dict = InboundShipments.from_dict(inbound_shipments_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


