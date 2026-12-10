# CreateLoa

Digital Letter of Authorization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**products** | [**List[CreateProduct]**](CreateProduct.md) | Specification of services that the given LOA document is valid for. | 
**requestor** | [**Party**](Party.md) |  | 
**provider** | [**PartyContacts**](PartyContacts.md) |  | 
**notes** | **str** | Additional information, added to the Digital LOA document, that should be taken under consideration. | [optional] 
**expiry_date_time** | **datetime** | Digital LOA expiration date. | [optional] 

## Example

```python
from equinix.services.diloav1.models.create_loa import CreateLoa

# TODO update the JSON string below
json = "{}"
# create an instance of CreateLoa from a JSON string
create_loa_instance = CreateLoa.from_json(json)
# print the JSON string representation of the object
print(CreateLoa.to_json())

# convert the object into a dict
create_loa_dict = create_loa_instance.to_dict()
# create an instance of CreateLoa from a dict
create_loa_from_dict = CreateLoa.from_dict(create_loa_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


