# DedicatedPortDefaultConfigurationsPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[DedicatedPortDefaultConfiguration]**](DedicatedPortDefaultConfiguration.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.dedicated_port_default_configurations_page import DedicatedPortDefaultConfigurationsPage

# TODO update the JSON string below
json = "{}"
# create an instance of DedicatedPortDefaultConfigurationsPage from a JSON string
dedicated_port_default_configurations_page_instance = DedicatedPortDefaultConfigurationsPage.from_json(json)
# print the JSON string representation of the object
print(DedicatedPortDefaultConfigurationsPage.to_json())

# convert the object into a dict
dedicated_port_default_configurations_page_dict = dedicated_port_default_configurations_page_instance.to_dict()
# create an instance of DedicatedPortDefaultConfigurationsPage from a dict
dedicated_port_default_configurations_page_from_dict = DedicatedPortDefaultConfigurationsPage.from_dict(dedicated_port_default_configurations_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


