# LoaChange

LOA change record

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_date_time** | **datetime** | Date and time of Digital LOA change creation. | [optional] 
**updated_date_time** | **datetime** | Date and time of Digital LOA change update. | [optional] 
**data** | **str** | Changes to Digital LOA according to JSON representation. | [optional] 
**description** | **str** | Additional Digital LOA change information. | [optional] 
**href** | **str** | Digital LOA document URI. | [optional] 
**links** | [**List[Link]**](Link.md) | HATEOAS links specifying possible follow-up interactions. | [optional] 
**type** | [**LoaChangeType**](LoaChangeType.md) |  | [optional] 
**uuid** | **UUID** | Digital LOA change unique identifier. | [optional] 
**status** | [**LoaChangeStatus**](LoaChangeStatus.md) |  | [optional] 
**result** | [**ChangeResult**](ChangeResult.md) |  | [optional] 

## Example

```python
from equinix.services.diloav1.models.loa_change import LoaChange

# TODO update the JSON string below
json = "{}"
# create an instance of LoaChange from a JSON string
loa_change_instance = LoaChange.from_json(json)
# print the JSON string representation of the object
print(LoaChange.to_json())

# convert the object into a dict
loa_change_dict = loa_change_instance.to_dict()
# create an instance of LoaChange from a dict
loa_change_from_dict = LoaChange.from_dict(loa_change_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


