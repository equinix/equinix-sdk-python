# ServicePrice

Properties of this object can be used in search in form of JsonPointers unless speficied otherwise.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**uuid** | **UUID** | Unique identifier assigned to the service. Either the uuid or the remaining attributes must be supplied. | [optional] 
**type** | [**ServicePriceType**](ServicePriceType.md) |  | [optional] 
**bandwidth** | **int** | Connection bandwidth (Mbps). | [optional] 
**min_bandwidth_commit** | **int** | Minimum bandwidth commit (Mbps). Used in case of Burst Based billing. | [optional] 
**billing** | [**ServicePriceBilling**](ServicePriceBilling.md) |  | [optional] [default to ServicePriceBilling.FIXED]
**use_case** | [**ServicePriceUseCase**](ServicePriceUseCase.md) |  | [optional] 
**connection** | [**ConnectionPrice**](ConnectionPrice.md) |  | [optional] 
**routing_protocol** | [**RoutingProtocol**](RoutingProtocol.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.service_price import ServicePrice

# TODO update the JSON string below
json = "{}"
# create an instance of ServicePrice from a JSON string
service_price_instance = ServicePrice.from_json(json)
# print the JSON string representation of the object
print(ServicePrice.to_json())

# convert the object into a dict
service_price_dict = service_price_instance.to_dict()
# create an instance of ServicePrice from a dict
service_price_from_dict = ServicePrice.from_dict(service_price_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


