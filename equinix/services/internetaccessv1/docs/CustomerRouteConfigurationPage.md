# CustomerRouteConfigurationPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[CustomerRouteConfiguration]**](CustomerRouteConfiguration.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.customer_route_configuration_page import CustomerRouteConfigurationPage

# TODO update the JSON string below
json = "{}"
# create an instance of CustomerRouteConfigurationPage from a JSON string
customer_route_configuration_page_instance = CustomerRouteConfigurationPage.from_json(json)
# print the JSON string representation of the object
print(CustomerRouteConfigurationPage.to_json())

# convert the object into a dict
customer_route_configuration_page_dict = customer_route_configuration_page_instance.to_dict()
# create an instance of CustomerRouteConfigurationPage from a dict
customer_route_configuration_page_from_dict = CustomerRouteConfigurationPage.from_dict(customer_route_configuration_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


