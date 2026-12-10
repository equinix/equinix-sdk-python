# LocationsDetailsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cross_connects** | [**List[LocationsDetails]**](LocationsDetails.md) |  | [optional] 

## Example

```python
from equinix.services.lookupv2.models.locations_details_response import LocationsDetailsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of LocationsDetailsResponse from a JSON string
locations_details_response_instance = LocationsDetailsResponse.from_json(json)
# print the JSON string representation of the object
print(LocationsDetailsResponse.to_json())

# convert the object into a dict
locations_details_response_dict = locations_details_response_instance.to_dict()
# create an instance of LocationsDetailsResponse from a dict
locations_details_response_from_dict = LocationsDetailsResponse.from_dict(locations_details_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


