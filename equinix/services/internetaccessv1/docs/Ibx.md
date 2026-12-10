# Ibx

IBX object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** |  | 
**country_code** | **str** |  | [optional] 
**country_name** | **str** |  | [optional] 
**region** | [**IbxRegion**](IbxRegion.md) |  | [optional] 
**metro_code** | **str** |  | [optional] 
**metro_name** | **str** |  | [optional] 
**ibx** | **str** | IBX data center code | [optional] 
**geo_coordinates** | [**GeoCoordinates**](GeoCoordinates.md) |  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.ibx import Ibx

# TODO update the JSON string below
json = "{}"
# create an instance of Ibx from a JSON string
ibx_instance = Ibx.from_json(json)
# print the JSON string representation of the object
print(Ibx.to_json())

# convert the object into a dict
ibx_dict = ibx_instance.to_dict()
# create an instance of Ibx from a dict
ibx_from_dict = Ibx.from_dict(ibx_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


