# Negotiations

Negotiations message with alternative date and time

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reference_id** | **str** | Reference id / internal id for customer to identify the actionable order line | [optional] 
**order_requested_date_time** | **datetime** | Customer requested order date and time at point of order. | [optional] 
**proposed_date_time** | **datetime** | Alternative / revised date and time proposed by Equinix for fulfilling the order request. | [optional] 
**expiration_date_time** | **datetime** | Validity date and time of the negotiation. Negotiations request after this date will no longer be valid. | [optional] 
**created_date_time** | **datetime** | Negotiations message created date and time by operations team | [optional] 
**expedited** | **bool** | When &#x60;true,&#x60; requested order is an expedite order | [optional] 
**message** | **str** | Negotiations message | [optional] 

## Example

```python
from equinix.services.ordersv2.models.negotiations import Negotiations

# TODO update the JSON string below
json = "{}"
# create an instance of Negotiations from a JSON string
negotiations_instance = Negotiations.from_json(json)
# print the JSON string representation of the object
print(Negotiations.to_json())

# convert the object into a dict
negotiations_dict = negotiations_instance.to_dict()
# create an instance of Negotiations from a dict
negotiations_from_dict = Negotiations.from_dict(negotiations_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


