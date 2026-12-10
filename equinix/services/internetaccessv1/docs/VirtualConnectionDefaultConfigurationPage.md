# VirtualConnectionDefaultConfigurationPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[VirtualConnectionDefaultConfiguration]**](VirtualConnectionDefaultConfiguration.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.virtual_connection_default_configuration_page import VirtualConnectionDefaultConfigurationPage

# TODO update the JSON string below
json = "{}"
# create an instance of VirtualConnectionDefaultConfigurationPage from a JSON string
virtual_connection_default_configuration_page_instance = VirtualConnectionDefaultConfigurationPage.from_json(json)
# print the JSON string representation of the object
print(VirtualConnectionDefaultConfigurationPage.to_json())

# convert the object into a dict
virtual_connection_default_configuration_page_dict = virtual_connection_default_configuration_page_instance.to_dict()
# create an instance of VirtualConnectionDefaultConfigurationPage from a dict
virtual_connection_default_configuration_page_from_dict = VirtualConnectionDefaultConfigurationPage.from_dict(virtual_connection_default_configuration_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


