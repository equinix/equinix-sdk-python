# VirtualBandwidthConfigurationPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[VirtualBandwidthConfiguration]**](VirtualBandwidthConfiguration.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_bandwidth_configuration_page import VirtualBandwidthConfigurationPage

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualBandwidthConfigurationPage from a JSON string
virtual_bandwidth_configuration_page_instance = VirtualBandwidthConfigurationPage.from_json(json)
# print the JSON string representation of the object
print(VirtualBandwidthConfigurationPage.to_json())

# convert the object into a dict
virtual_bandwidth_configuration_page_dict = virtual_bandwidth_configuration_page_instance.to_dict()
# create an instance of VirtualBandwidthConfigurationPage from a dict
virtual_bandwidth_configuration_page_from_dict = VirtualBandwidthConfigurationPage.from_dict(virtual_bandwidth_configuration_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


