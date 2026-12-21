# ServiceCreateResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**description** | **str** |  | [optional] 
**type** | [**ServiceType**](ServiceType.md) |  | 
**connections** | [**List[Connection]**](Connection.md) | Collection of service connections uuids | 
**routing_protocol** | [**RoutingProtocolReadModel**](RoutingProtocolReadModel.md) |  | 
**bandwidth** | **int** | Service bandwidth in Mbps | [optional] 
**project** | [**ProjectReadModel**](ProjectReadModel.md) |  | [optional] 
**account** | [**Account**](Account.md) |  | [optional] 
**change** | [**Change**](Change.md) |  | 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | [optional] 
**order** | [**ServiceOrderReadModel**](ServiceOrderReadModel.md) |  | [optional] 
**uuid** | **UUID** | Service identifier | 
**state** | [**ServiceState**](ServiceState.md) |  | 
**use_case** | [**UseCase**](UseCase.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.service_create_response import ServiceCreateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceCreateResponse from a JSON string
service_create_response_instance = ServiceCreateResponse.from_json(json)
# print the JSON string representation of the object
print(ServiceCreateResponse.to_json())

# convert the object into a dict
service_create_response_dict = service_create_response_instance.to_dict()
# create an instance of ServiceCreateResponse from a dict
service_create_response_from_dict = ServiceCreateResponse.from_dict(service_create_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


