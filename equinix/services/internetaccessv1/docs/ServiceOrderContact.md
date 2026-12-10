# ServiceOrderContact


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ContactType**](ContactType.md) |  | 
**first_name** | **str** |  | [optional] 
**last_name** | **str** |  | [optional] 
**timezone** | **str** |  | [optional] 
**notes** | **str** |  | [optional] 
**availability** | [**ContactRequestAvailability**](ContactRequestAvailability.md) |  | [optional] 
**details** | [**List[ContactRequestDetails]**](ContactRequestDetails.md) |  | [optional] 
**registered_user** | **str** | Identifies (e.g., userName) a registered user. If a registered user is specified, then firstName/lastName need not be provided  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.service_order_contact import ServiceOrderContact

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceOrderContact from a JSON string
service_order_contact_instance = ServiceOrderContact.from_json(json)
# print the JSON string representation of the object
print(ServiceOrderContact.to_json())

# convert the object into a dict
service_order_contact_dict = service_order_contact_instance.to_dict()
# create an instance of ServiceOrderContact from a dict
service_order_contact_from_dict = ServiceOrderContact.from_dict(service_order_contact_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


