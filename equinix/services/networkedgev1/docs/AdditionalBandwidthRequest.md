# AdditionalBandwidthRequest

Request to update additional bandwidth

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**additional_bandwidth** | **int** | Additional bandwidth in Mbps. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.additional_bandwidth_request import AdditionalBandwidthRequest

# TODO update the JSON string below
json = "{}"
# create an instance of AdditionalBandwidthRequest from a JSON string
additional_bandwidth_request_instance = AdditionalBandwidthRequest.from_json(json)
# print the JSON string representation of the object
print(AdditionalBandwidthRequest.to_json())

# convert the object into a dict
additional_bandwidth_request_dict = additional_bandwidth_request_instance.to_dict()
# create an instance of AdditionalBandwidthRequest from a dict
additional_bandwidth_request_from_dict = AdditionalBandwidthRequest.from_dict(additional_bandwidth_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


