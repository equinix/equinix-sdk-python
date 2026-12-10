# ImpactedServices

Details of impacted services during downtime

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**service_name** | **str** | The name of the impacted service. | [optional] 
**impact** | **str** | The type of impact, whether the impacted service is down or delayed. | [optional] 
**service_start_date_time** | **datetime** | Start of the downtime of the service. | [optional] 
**service_end_date_time** | **datetime** | End of the downtime of the service. | [optional] 
**error_message** | **str** | Downtime message of the service. | [optional] 

## Example

```python
from equinix.services.networkedgev1.models.impacted_services import ImpactedServices

# TODO update the JSON string below
json = "{}"
# create an instance of ImpactedServices from a JSON string
impacted_services_instance = ImpactedServices.from_json(json)
# print the JSON string representation of the object
print(ImpactedServices.to_json())

# convert the object into a dict
impacted_services_dict = impacted_services_instance.to_dict()
# create an instance of ImpactedServices from a dict
impacted_services_from_dict = ImpactedServices.from_dict(impacted_services_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


