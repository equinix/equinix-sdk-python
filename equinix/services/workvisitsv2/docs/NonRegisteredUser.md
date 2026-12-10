# NonRegisteredUser

Contact information of a non-registered contact, including contact details.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_name** | **str** | First name of the contact. | 
**last_name** | **str** | Last name of the contact. | 
**details** | [**List[ContactsRequestDetails]**](ContactsRequestDetails.md) | Reference of the related party, could be a party reference or a party role reference | [optional] 

## Example

```python
from equinix.services.workvisitsv2.models.non_registered_user import NonRegisteredUser

# TODO update the JSON string below
json = "{}"
# create an instance of NonRegisteredUser from a JSON string
non_registered_user_instance = NonRegisteredUser.from_json(json)
# print the JSON string representation of the object
print(NonRegisteredUser.to_json())

# convert the object into a dict
non_registered_user_dict = non_registered_user_instance.to_dict()
# create an instance of NonRegisteredUser from a dict
non_registered_user_from_dict = NonRegisteredUser.from_dict(non_registered_user_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


