# ShipmentUnpackRequestServiceDetails

Shipment Unpacking

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**inbound_shipment_order_number** | **str** | Inbound Shipment Order Number | 
**copy_of_packing_slip_needed** | **bool** | Copy of Packaging Slip Needed? | 
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 
**discard_shipment_material** | **bool** | Discard Shipment Material? | 

## Example

```python
from equinix.services.smarthandsv1.models.shipment_unpack_request_service_details import ShipmentUnpackRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ShipmentUnpackRequestServiceDetails from a JSON string
shipment_unpack_request_service_details_instance = ShipmentUnpackRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(ShipmentUnpackRequestServiceDetails.to_json())

# convert the object into a dict
shipment_unpack_request_service_details_dict = shipment_unpack_request_service_details_instance.to_dict()
# create an instance of ShipmentUnpackRequestServiceDetails from a dict
shipment_unpack_request_service_details_from_dict = ShipmentUnpackRequestServiceDetails.from_dict(shipment_unpack_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


