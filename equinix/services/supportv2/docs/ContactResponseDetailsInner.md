# ContactResponseDetailsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ContactResponseDetailsInnerType**](ContactResponseDetailsInnerType.md) |  | [optional] 
**value** | **str** | Corresponding value according to the Communication Type. | [optional] 

## Example

```python
from equinix.services.supportv2.models.contact_response_details_inner import ContactResponseDetailsInner

# TODO update the JSON string below
json = "{}"
# create an instance of ContactResponseDetailsInner from a JSON string
contact_response_details_inner_instance = ContactResponseDetailsInner.from_json(json)
# print the JSON string representation of the object
print(ContactResponseDetailsInner.to_json())

# convert the object into a dict
contact_response_details_inner_dict = contact_response_details_inner_instance.to_dict()
# create an instance of ContactResponseDetailsInner from a dict
contact_response_details_inner_from_dict = ContactResponseDetailsInner.from_dict(contact_response_details_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


