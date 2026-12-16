# Loa

Digital Letter of Authorization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **str** | User-friendly Digital LOA document identifier. | [optional] 
**uuid** | **UUID** | Digital LOA document identifier. | [optional] 
**state** | [**State**](State.md) |  | [optional] 
**products** | [**List[Product]**](Product.md) | Specification of services that the given LOA document is valid for. | [optional] 
**requestor** | [**Party**](Party.md) |  | [optional] 
**provider** | [**Party**](Party.md) |  | [optional] 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) | HATEOAS links specifying possible follow-up interactions. | [optional] 
**notes** | **str** | Additional information to be considered. | [optional] 
**expiry_date_time** | **datetime** | Digital LOA document expiration date. | [optional] 
**href** | **str** | Digital LOA document URI. | [optional] 

## Example

```python
from equinix.services.diloav1.models.loa import Loa

# TODO update the JSON string below
json = "{}"
# create an instance of Loa from a JSON string
loa_instance = Loa.from_json(json)
# print the JSON string representation of the object
print(Loa.to_json())

# convert the object into a dict
loa_dict = loa_instance.to_dict()
# create an instance of Loa from a dict
loa_from_dict = Loa.from_dict(loa_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


