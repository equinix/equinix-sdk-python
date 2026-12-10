# ContactRequestDetails


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ContactRequestDetailsType**](ContactRequestDetailsType.md) |  | [optional] 
**value** | **str** |  | [optional] 
**notes** | **str** |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.contact_request_details import ContactRequestDetails

# TODO update the JSON string below
json = "{}"
# create an instance of ContactRequestDetails from a JSON string
contact_request_details_instance = ContactRequestDetails.from_json(json)
# print the JSON string representation of the object
print(ContactRequestDetails.to_json())

# convert the object into a dict
contact_request_details_dict = contact_request_details_instance.to_dict()
# create an instance of ContactRequestDetails from a dict
contact_request_details_from_dict = ContactRequestDetails.from_dict(contact_request_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


