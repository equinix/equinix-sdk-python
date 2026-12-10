# CreateLoaRequest

Create Digital Letter of Authorization request

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | IBX data center identifier. | 
**requested_number** | **int** | Number of requested connections. | 
**requestor** | [**PartyContacts**](PartyContacts.md) |  | 
**provider** | [**Party**](Party.md) |  | 
**notes** | **str** | Additional information to be considered. | [optional] 

## Example

```python
from equinix.services.diloav1.models.create_loa_request import CreateLoaRequest

# TODO update the JSON string below
json = "{}"
# create an instance of CreateLoaRequest from a JSON string
create_loa_request_instance = CreateLoaRequest.from_json(json)
# print the JSON string representation of the object
print(CreateLoaRequest.to_json())

# convert the object into a dict
create_loa_request_dict = create_loa_request_instance.to_dict()
# create an instance of CreateLoaRequest from a dict
create_loa_request_from_dict = CreateLoaRequest.from_dict(create_loa_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


