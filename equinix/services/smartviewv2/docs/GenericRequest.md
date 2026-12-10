# GenericRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_no** | **str** | customer account number | [optional] 
**ibx** | **str** | ibx code | [optional] 
**classification** | **str** | asset classification | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.generic_request import GenericRequest

# TODO update the JSON string below
json = "{}"
# create an instance of GenericRequest from a JSON string
generic_request_instance = GenericRequest.from_json(json)
# print the JSON string representation of the object
print(GenericRequest.to_json())

# convert the object into a dict
generic_request_dict = generic_request_instance.to_dict()
# create an instance of GenericRequest from a dict
generic_request_from_dict = GenericRequest.from_dict(generic_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


