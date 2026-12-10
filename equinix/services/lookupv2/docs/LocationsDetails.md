# LocationsDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | IBX locations code | [optional] 
**access_restricted** | **bool** | IBX access is restricted when the value is &#x60;true&#x60; | [optional] [default to False]
**special_privilege** | **bool** | When set to &#x60;true&#x60;, user will be allowed to access IBXs with restricted access. This only applies for specific partners | [optional] [default to False]
**accounts** | [**List[Accounts]**](Accounts.md) |  | [optional] 
**cages** | [**List[CageDetails]**](CageDetails.md) |  | [optional] 

## Example

```python
from equinix.services.lookupv2.models.locations_details import LocationsDetails

# TODO update the JSON string below
json = "{}"
# create an instance of LocationsDetails from a JSON string
locations_details_instance = LocationsDetails.from_json(json)
# print the JSON string representation of the object
print(LocationsDetails.to_json())

# convert the object into a dict
locations_details_dict = locations_details_instance.to_dict()
# create an instance of LocationsDetails from a dict
locations_details_from_dict = LocationsDetails.from_dict(locations_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


