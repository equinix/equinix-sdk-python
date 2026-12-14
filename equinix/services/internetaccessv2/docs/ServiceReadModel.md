# ServiceReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tags** | **List[str]** |  | [optional] 
**href** | **str** | Internet access URI | 
**uuid** | **UUID** | Service identifier | 
**type** | [**ServiceType**](ServiceType.md) |  | 
**name** | **str** | Name of the service This name should only contain spaces, the characters \&quot;_\&quot;, \&quot;-\&quot;, letters or numbers. The name cannot start or end with a \&quot;-\&quot;. This name can have only maximum of 24 characters  | 
**description** | **str** | Description of the service | [optional] 
**bandwidth** | **int** | Bandwidth of the service in Mbps | 
**billing** | [**ServiceBilling**](ServiceBilling.md) |  | 
**billing_enabled** | **bool** | Indicates whether the service is billed | 
**billing_start_date** | **date** | Contains billing start date, if the service is billed | [optional] 
**state** | [**ServiceState**](ServiceState.md) |  | 
**change** | [**Change**](Change.md) |  | 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | 
**connections** | [**List[ConnectionReadModel]**](ConnectionReadModel.md) |  | 
**routing_protocol** | [**RoutingProtocolReadModel**](RoutingProtocolReadModel.md) |  | 
**locations** | [**List[Location]**](Location.md) |  | 
**account** | [**Account**](Account.md) |  | 
**project** | [**ProjectReadModel**](ProjectReadModel.md) |  | 
**order** | [**ServiceOrderReadModel**](ServiceOrderReadModel.md) |  | 
**use_case** | [**UseCase**](UseCase.md) |  | 

## Example

```python
from equinix.services.internetaccessv2.models.service_read_model import ServiceReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceReadModel from a JSON string
service_read_model_instance = ServiceReadModel.from_json(json)
# print the JSON string representation of the object
print(ServiceReadModel.to_json())

# convert the object into a dict
service_read_model_dict = service_read_model_instance.to_dict()
# create an instance of ServiceReadModel from a dict
service_read_model_from_dict = ServiceReadModel.from_dict(service_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


