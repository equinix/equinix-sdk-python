# ShipmentModifyRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**contacts** | [**List[ContactRequestRegisteredUserUpdate]**](ContactRequestRegisteredUserUpdate.md) |  | [optional] 
**requested_date_time** | **datetime** | Date the requested date and time. | [optional] 
**details** | [**ShipmentModifyRequestDetails**](ShipmentModifyRequestDetails.md) |  | [optional] 

## Example

```python
from equinix.services.shipmentsv2.models.shipment_modify_request import ShipmentModifyRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ShipmentModifyRequest from a JSON string
shipment_modify_request_instance = ShipmentModifyRequest.from_json(json)
# print the JSON string representation of the object
print(ShipmentModifyRequest.to_json())

# convert the object into a dict
shipment_modify_request_dict = shipment_modify_request_instance.to_dict()
# create an instance of ShipmentModifyRequest from a dict
shipment_modify_request_from_dict = ShipmentModifyRequest.from_dict(shipment_modify_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


