# CageDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | Cage Unique space id | [optional] 
**type** | [**CageDetailsType**](CageDetailsType.md) |  | [optional] [default to CageDetailsType.PRIVATE]
**account_numbers** | **str** | Customer account number associated with cage | [optional] 
**cabinet_id** | **str** | Cabinet Unique space id | [optional] 
**cabinet_type** | [**CageDetailsCabinetType**](CageDetailsCabinetType.md) |  | [optional] 

## Example

```python
from equinix.services.lookupv2.models.cage_details import CageDetails

# TODO update the JSON string below
json = "{}"
# create an instance of CageDetails from a JSON string
cage_details_instance = CageDetails.from_json(json)
# print the JSON string representation of the object
print(CageDetails.to_json())

# convert the object into a dict
cage_details_dict = cage_details_instance.to_dict()
# create an instance of CageDetails from a dict
cage_details_from_dict = CageDetails.from_dict(cage_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


