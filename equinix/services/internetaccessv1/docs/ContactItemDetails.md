# ContactItemDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ContactItemDetailsType**](ContactItemDetailsType.md) |  | [optional] 
**value** | **str** |  | [optional] 
**notes** | **str** | Contact additional info  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.contact_item_details import ContactItemDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ContactItemDetails from a JSON string
contact_item_details_instance = ContactItemDetails.from_json(json)
# print the JSON string representation of the object
print(ContactItemDetails.to_json())

# convert the object into a dict
contact_item_details_dict = contact_item_details_instance.to_dict()
# create an instance of ContactItemDetails from a dict
contact_item_details_from_dict = ContactItemDetails.from_dict(contact_item_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


