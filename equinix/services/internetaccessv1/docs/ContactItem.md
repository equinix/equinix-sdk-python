# ContactItem


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Account URI | [optional] 
**type** | [**ContactItemType**](ContactItemType.md) |  | 
**registered_user** | **str** | Identifies (e.g., contactId, userId, userKey) a registered user.  | [optional] 
**first_name** | **str** |  | [optional] 
**last_name** | **str** |  | [optional] 
**timezone** | **str** |  | [optional] 
**availability** | [**ContactItemAvailability**](ContactItemAvailability.md) |  | [optional] 
**notes** | **str** | Describe any contact preferences  | [optional] 
**details** | [**List[ContactItemDetails]**](ContactItemDetails.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.contact_item import ContactItem

# TODO update the JSON string below
json = "{}"
# create an instance of ContactItem from a JSON string
contact_item_instance = ContactItem.from_json(json)
# print the JSON string representation of the object
print(ContactItem.to_json())

# convert the object into a dict
contact_item_dict = contact_item_instance.to_dict()
# create an instance of ContactItem from a dict
contact_item_from_dict = ContactItem.from_dict(contact_item_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


