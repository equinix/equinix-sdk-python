# PortConfigurationPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[PortConfiguration]**](PortConfiguration.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.port_configuration_page import PortConfigurationPage

# TODO update the JSON string below
json = "{}"
# create an instance of PortConfigurationPage from a JSON string
port_configuration_page_instance = PortConfigurationPage.from_json(json)
# print the JSON string representation of the object
print(PortConfigurationPage.to_json())

# convert the object into a dict
port_configuration_page_dict = port_configuration_page_instance.to_dict()
# create an instance of PortConfigurationPage from a dict
port_configuration_page_from_dict = PortConfigurationPage.from_dict(port_configuration_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


