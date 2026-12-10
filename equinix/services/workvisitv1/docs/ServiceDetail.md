# ServiceDetail


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**additional_details** | **str** | Any additional information related to work visit | [optional] 
**schedule** | [**ServiceDetailSchedule**](ServiceDetailSchedule.md) |  | 
**visitors** | [**List[Visitor]**](Visitor.md) |  | 
**open_cabinet** | **bool** |  | [optional] [default to False]
**supervision_required** | **bool** |  | [optional] [default to False]

## Example

```python
from equinix.services.workvisitv1.models.service_detail import ServiceDetail

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceDetail from a JSON string
service_detail_instance = ServiceDetail.from_json(json)
# print the JSON string representation of the object
print(ServiceDetail.to_json())

# convert the object into a dict
service_detail_dict = service_detail_instance.to_dict()
# create an instance of ServiceDetail from a dict
service_detail_from_dict = ServiceDetail.from_dict(service_detail_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


