# OutboundServiceDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outbound_request_description** | **str** |  | [optional] 
**estimated_date_time** | **datetime** | Date and time of received event (ISO Date)&lt;br&gt; Cannot in Past.  | 
**shipment_details** | [**OutboundServiceDetailShipmentDetails**](OutboundServiceDetailShipmentDetails.md) |  | 

## Example

```python
from equinix.services.shipmentsv1.models.outbound_service_detail import OutboundServiceDetail

# TODO update the JSON string below
json = "{}"
# create an instance of OutboundServiceDetail from a JSON string
outbound_service_detail_instance = OutboundServiceDetail.from_json(json)
# print the JSON string representation of the object
print(OutboundServiceDetail.to_json())

# convert the object into a dict
outbound_service_detail_dict = outbound_service_detail_instance.to_dict()
# create an instance of OutboundServiceDetail from a dict
outbound_service_detail_from_dict = OutboundServiceDetail.from_dict(outbound_service_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


