# ServiceBase


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**type** | [**ServiceType**](ServiceType.md) |  | 
**use_case** | [**UseCaseType**](UseCaseType.md) |  | 
**name** | **str** | Name of the service instance  | 
**description** | **str** | Description of the service instance  | [optional] 
**bandwidth** | **int** | Service bandwidth in Mbps  | 
**min_bandwidth_commit** | **int** | Service min bandwidth commit in Mbps  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.service_base import ServiceBase

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceBase from a JSON string
service_base_instance = ServiceBase.from_json(json)
# print the JSON string representation of the object
print(ServiceBase.to_json())

# convert the object into a dict
service_base_dict = service_base_instance.to_dict()
# create an instance of ServiceBase from a dict
service_base_from_dict = ServiceBase.from_dict(service_base_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


