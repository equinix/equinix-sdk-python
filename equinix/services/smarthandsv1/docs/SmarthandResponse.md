# SmarthandResponse

Order has been submitted successfully

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_number** | **str** | Order Number | 

## Example

```python
from equinix.services.smarthandsv1.models.smarthand_response import SmarthandResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SmarthandResponse from a JSON string
smarthand_response_instance = SmarthandResponse.from_json(json)
# print the JSON string representation of the object
print(SmarthandResponse.to_json())

# convert the object into a dict
smarthand_response_dict = smarthand_response_instance.to_dict()
# create an instance of SmarthandResponse from a dict
smarthand_response_from_dict = SmarthandResponse.from_dict(smarthand_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


