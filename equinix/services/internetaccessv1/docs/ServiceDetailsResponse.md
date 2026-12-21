# ServiceDetailsResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Internet access URI | 
**uuid** | **UUID** | Equinix-assigned internet access identifier | 
**type** | [**ServiceType**](ServiceType.md) |  | 
**name** | **str** | Name of the service This name should only contain spaces, the characters \&quot;_\&quot;, \&quot;-\&quot;, letters or numbers. The name cannot start or end with a \&quot;-\&quot;. This name can have only maximum of 24 characters  | 
**description** | **str** | Description of the service | [optional] 
**bandwidth** | **int** | Bandwidth of the service in Mbps | 
**billing** | [**ServiceBilling**](ServiceBilling.md) |  | 
**state** | [**ServiceState**](ServiceState.md) |  | 
**draft** | **bool** | Describes if the service is a draft | 
**use_case** | [**ServiceUseCase**](ServiceUseCase.md) |  | 
**change** | [**Change**](Change.md) |  | 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | 
**connections** | [**List[ConnectionReadModel]**](ConnectionReadModel.md) |  | 
**routing_protocols** | [**List[RoutingProtocolReadModel]**](RoutingProtocolReadModel.md) |  | 
**account** | [**Account**](Account.md) |  | 
**project** | [**ProjectReadModel**](ProjectReadModel.md) |  | [optional] 
**order** | [**OrderReadModel**](OrderReadModel.md) |  | 
**tags** | **List[str]** |  | [optional] 
**links** | [**List[Link]**](Link.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.service_details_response import ServiceDetailsResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceDetailsResponse from a JSON string
service_details_response_instance = ServiceDetailsResponse.from_json(json)
# print the JSON string representation of the object
print(ServiceDetailsResponse.to_json())

# convert the object into a dict
service_details_response_dict = service_details_response_instance.to_dict()
# create an instance of ServiceDetailsResponse from a dict
service_details_response_from_dict = ServiceDetailsResponse.from_dict(service_details_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


