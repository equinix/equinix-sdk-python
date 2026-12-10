# ConnectionServicesDetailsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | [**ConnectionServices**](ConnectionServices.md) |  | [optional] 
**media_types** | [**List[ConnectionServicesDetailsInnerMediaTypesInner]**](ConnectionServicesDetailsInnerMediaTypesInner.md) |  | [optional] 

## Example

```python
from equinix.services.lookupv2.models.connection_services_details_inner import ConnectionServicesDetailsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectionServicesDetailsInner from a JSON string
connection_services_details_inner_instance = ConnectionServicesDetailsInner.from_json(json)
# print the JSON string representation of the object
print(ConnectionServicesDetailsInner.to_json())

# convert the object into a dict
connection_services_details_inner_dict = connection_services_details_inner_instance.to_dict()
# create an instance of ConnectionServicesDetailsInner from a dict
connection_services_details_inner_from_dict = ConnectionServicesDetailsInner.from_dict(connection_services_details_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


