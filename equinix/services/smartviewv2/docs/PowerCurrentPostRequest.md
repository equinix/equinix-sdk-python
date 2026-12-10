# PowerCurrentPostRequest

date and corresponding values

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_no** | **str** | Customer Account Number | [optional] 
**ibx** | **str** | trending values | [optional] 
**level_type** | [**PowerCurrentPostRequestLevelType**](PowerCurrentPostRequestLevelType.md) |  | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.power_current_post_request import PowerCurrentPostRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PowerCurrentPostRequest from a JSON string
power_current_post_request_instance = PowerCurrentPostRequest.from_json(json)
# print the JSON string representation of the object
print(PowerCurrentPostRequest.to_json())

# convert the object into a dict
power_current_post_request_dict = power_current_post_request_instance.to_dict()
# create an instance of PowerCurrentPostRequest from a dict
power_current_post_request_from_dict = PowerCurrentPostRequest.from_dict(power_current_post_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


