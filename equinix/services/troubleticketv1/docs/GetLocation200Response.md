# GetLocation200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**locations** | [**List[Location]**](Location.md) |  | [optional] 

## Example

```python
from equinix.services.troubleticketv1.models.get_location200_response import GetLocation200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetLocation200Response from a JSON string
get_location200_response_instance = GetLocation200Response.from_json(json)
# print the JSON string representation of the object
print(GetLocation200Response.to_json())

# convert the object into a dict
get_location200_response_dict = get_location200_response_instance.to_dict()
# create an instance of GetLocation200Response from a dict
get_location200_response_from_dict = GetLocation200Response.from_dict(get_location200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


