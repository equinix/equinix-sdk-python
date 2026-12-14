# LoaBasic

Created Digital Letter of Authorization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**token** | **str** | User-friendly Digital LOA document identifier. | [optional] 
**uuid** | **UUID** | Digital LOA document identifier. | [optional] 
**state** | [**State**](State.md) |  | [optional] 
**draft** | **bool** | Default: false | [optional] 
**change_log** | [**ChangeLog**](ChangeLog.md) |  | [optional] 
**links** | [**List[Link]**](Link.md) | HATEOAS links specifying possible follow-up interactions. | [optional] 
**change** | [**Change**](Change.md) |  | [optional] 
**expiry_date_time** | **datetime** | Digital LOA document expiration date. | [optional] 
**href** | **str** | Digital LOA document URI. | [optional] 

## Example

```python
from equinix.services.diloav1.models.loa_basic import LoaBasic

# TODO update the JSON string below
json = "{}"
# create an instance of LoaBasic from a JSON string
loa_basic_instance = LoaBasic.from_json(json)
# print the JSON string representation of the object
print(LoaBasic.to_json())

# convert the object into a dict
loa_basic_dict = loa_basic_instance.to_dict()
# create an instance of LoaBasic from a dict
loa_basic_from_dict = LoaBasic.from_dict(loa_basic_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


