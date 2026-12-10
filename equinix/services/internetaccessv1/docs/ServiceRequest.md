# ServiceRequest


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
**billing** | [**BillingType**](BillingType.md) |  | [optional] [default to BillingType.FIXED]
**connections** | [**List[Connection]**](Connection.md) | Collection of service connections  | 
**draft** | **bool** |  | [optional] [default to False]
**routing_protocols** | [**List[RoutingProtocolRequest]**](RoutingProtocolRequest.md) | Collection of routing protocols  | 
**order** | [**ServiceOrderRequest**](ServiceOrderRequest.md) |  | [optional] 
**account** | [**CustomerBillingAccount**](CustomerBillingAccount.md) |  | 
**project** | [**Project**](Project.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.service_request import ServiceRequest

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceRequest from a JSON string
service_request_instance = ServiceRequest.from_json(json)
# print the JSON string representation of the object
print(ServiceRequest.to_json())

# convert the object into a dict
service_request_dict = service_request_instance.to_dict()
# create an instance of ServiceRequest from a dict
service_request_from_dict = ServiceRequest.from_dict(service_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


