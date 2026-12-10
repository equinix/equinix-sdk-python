# WorkvisitAdditionalDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**open_cabinet** | **bool** | Equinix Technicial to help to open the cage and an additional charge incured by the customer | [optional] [default to False]
**visit_start_date_time** | **datetime** |  | [optional] 
**visit_end_date_time** | **datetime** |  | [optional] 
**visitors** | [**List[WorkvisitAdditionalDetailsVisitorsInner]**](WorkvisitAdditionalDetailsVisitorsInner.md) | The maximum limit for non registered visitors is 50 | [optional] 

## Example

```python
from equinix.services.workvisitsv2.models.workvisit_additional_details import WorkvisitAdditionalDetails

# TODO update the JSON string below
json = "{}"
# create an instance of WorkvisitAdditionalDetails from a JSON string
workvisit_additional_details_instance = WorkvisitAdditionalDetails.from_json(json)
# print the JSON string representation of the object
print(WorkvisitAdditionalDetails.to_json())

# convert the object into a dict
workvisit_additional_details_dict = workvisit_additional_details_instance.to_dict()
# create an instance of WorkvisitAdditionalDetails from a dict
workvisit_additional_details_from_dict = WorkvisitAdditionalDetails.from_dict(workvisit_additional_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


