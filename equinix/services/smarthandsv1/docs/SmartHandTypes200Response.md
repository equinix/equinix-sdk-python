# SmartHandTypes200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**smarthands** | [**List[SmarthandType]**](SmarthandType.md) |  | [optional] 

## Example

```python
from equinix.services.smarthandsv1.models.smart_hand_types200_response import SmartHandTypes200Response

# TODO update the JSON string below
json = "{}"
# create an instance of SmartHandTypes200Response from a JSON string
smart_hand_types200_response_instance = SmartHandTypes200Response.from_json(json)
# print the JSON string representation of the object
print(SmartHandTypes200Response.to_json())

# convert the object into a dict
smart_hand_types200_response_dict = smart_hand_types200_response_instance.to_dict()
# create an instance of SmartHandTypes200Response from a dict
smart_hand_types200_response_from_dict = SmartHandTypes200Response.from_dict(smart_hand_types200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


