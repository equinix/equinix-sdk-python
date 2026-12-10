# CagesDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | ID of the cage that is scheduled for work visit | 
**account_number** | **str** | Customer account number that is linked to the cage. | [optional] 
**cabinet_id** | **str** | The unique ID of cabinet. Provide cabinet ID if you want to limit access to specific cabinets. | [optional] 

## Example

```python
from equinix.services.workvisitsv2.models.cages_details import CagesDetails

# TODO update the JSON string below
json = "{}"
# create an instance of CagesDetails from a JSON string
cages_details_instance = CagesDetails.from_json(json)
# print the JSON string representation of the object
print(CagesDetails.to_json())

# convert the object into a dict
cages_details_dict = cages_details_instance.to_dict()
# create an instance of CagesDetails from a dict
cages_details_from_dict = CagesDetails.from_dict(cages_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


