# ConnectionServicesPage


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pagination** | [**Pagination**](Pagination.md) |  | 
**data** | [**List[ConnectionService]**](ConnectionService.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.connection_services_page import ConnectionServicesPage

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectionServicesPage from a JSON string
connection_services_page_instance = ConnectionServicesPage.from_json(json)
# print the JSON string representation of the object
print(ConnectionServicesPage.to_json())

# convert the object into a dict
connection_services_page_dict = connection_services_page_instance.to_dict()
# create an instance of ConnectionServicesPage from a dict
connection_services_page_from_dict = ConnectionServicesPage.from_dict(connection_services_page_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


