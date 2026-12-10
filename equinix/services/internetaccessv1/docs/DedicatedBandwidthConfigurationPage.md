# DedicatedBandwidthConfigurationPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[DedicatedBandwidthConfiguration]**](DedicatedBandwidthConfiguration.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_bandwidth_configuration_page import DedicatedBandwidthConfigurationPage

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedBandwidthConfigurationPage from a JSON string
dedicated_bandwidth_configuration_page_instance = DedicatedBandwidthConfigurationPage.from_json(json)
# print the JSON string representation of the object
print(DedicatedBandwidthConfigurationPage.to_json())

# convert the object into a dict
dedicated_bandwidth_configuration_page_dict = dedicated_bandwidth_configuration_page_instance.to_dict()
# create an instance of DedicatedBandwidthConfigurationPage from a dict
dedicated_bandwidth_configuration_page_from_dict = DedicatedBandwidthConfigurationPage.from_dict(dedicated_bandwidth_configuration_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


