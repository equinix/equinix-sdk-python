# OtherRequestServiceDetails

Other

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope_of_work** | **str** | Enter any additional details that will help our technicians execute your request. You may also attach your scope of work as a document if you exceed the character limit in this field. | 

## Example

```python
from equinix.services.smarthandsv1.models.other_request_service_details import OtherRequestServiceDetails

# TODO update the JSON string below
json = "{}"
# create an instance of OtherRequestServiceDetails from a JSON string
other_request_service_details_instance = OtherRequestServiceDetails.from_json(json)
# print the JSON string representation of the object
print(OtherRequestServiceDetails.to_json())

# convert the object into a dict
other_request_service_details_dict = other_request_service_details_instance.to_dict()
# create an instance of OtherRequestServiceDetails from a dict
other_request_service_details_from_dict = OtherRequestServiceDetails.from_dict(other_request_service_details_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


