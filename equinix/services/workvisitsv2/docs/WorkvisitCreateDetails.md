# WorkvisitCreateDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**open_cabinet** | **bool** | Equinix Technicial to help to open the cage and an additional charge incured by the customer | [optional] [default to False]
**visit_start_date_time** | **datetime** |  | 
**visit_end_date_time** | **datetime** |  | 
**visitors** | [**List[WorkvisitAdditionalDetailsVisitorsInner]**](WorkvisitAdditionalDetailsVisitorsInner.md) | The maximum limit for non registered visitors is 50 | 
**cages** | [**List[CagesDetails]**](CagesDetails.md) |  | 

## Example

```python
from equinix.services.workvisitsv2.models.workvisit_create_details import WorkvisitCreateDetails

# TODO update the JSON string below
json = "{}"
# create an instance of WorkvisitCreateDetails from a JSON string
workvisit_create_details_instance = WorkvisitCreateDetails.from_json(json)
# print the JSON string representation of the object
print(WorkvisitCreateDetails.to_json())

# convert the object into a dict
workvisit_create_details_dict = workvisit_create_details_instance.to_dict()
# create an instance of WorkvisitCreateDetails from a dict
workvisit_create_details_from_dict = WorkvisitCreateDetails.from_dict(workvisit_create_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


