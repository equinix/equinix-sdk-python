# InboundServiceDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shipment_details** | [**InboundServiceDetailShipmentDetails**](InboundServiceDetailShipmentDetails.md) |  | 
**deliver_to_cage** | **bool** | Deliver To cage | [optional] 
**inbound_request_description** | **str** | Scope of work | [optional] 
**storage_id** | **str** | Storage ID | [optional] 
**estimated_date_time** | **datetime** | estimatedDateTime of Shipment (ISO Date)&lt;br&gt; Cannot in Past.  | 

## Example

```python
from equinix.services.shipmentsv1.models.inbound_service_detail import InboundServiceDetail

# TODO update the JSON string below
json = "{}"
# create an instance of InboundServiceDetail from a JSON string
inbound_service_detail_instance = InboundServiceDetail.from_json(json)
# print the JSON string representation of the object
print(InboundServiceDetail.to_json())

# convert the object into a dict
inbound_service_detail_dict = inbound_service_detail_instance.to_dict()
# create an instance of InboundServiceDetail from a dict
inbound_service_detail_from_dict = InboundServiceDetail.from_dict(inbound_service_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


