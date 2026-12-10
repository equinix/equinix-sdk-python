# Location

Location

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **str** | IBX data center identifier. | 
**region** | [**LocationRegion**](LocationRegion.md) |  | 
**metro_name** | **str** | Metropolitan area name. | 
**metro_code** | **str** | Metropolitan area identifier. | 
**country_code** | **str** | Country code. | 
**address** | **str** | IBX data center address information. | 

## Example

```python
from equinix.services.diloav1.models.location import Location

# TODO update the JSON string below
json = "{}"
# create an instance of Location from a JSON string
location_instance = Location.from_json(json)
# print the JSON string representation of the object
print(Location.to_json())

# convert the object into a dict
location_dict = location_instance.to_dict()
# create an instance of Location from a dict
location_from_dict = Location.from_dict(location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


