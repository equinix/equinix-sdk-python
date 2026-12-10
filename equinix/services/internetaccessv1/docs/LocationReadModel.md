# LocationReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | **str** | Location URI | 
**region** | [**LocationReadModelRegion**](LocationReadModelRegion.md) |  | 
**metro_name** | **str** | Name of the city in which a specified Equinix asset is located. | 
**metro_code** | **str** | Two-letter prefix indicating the metropolitan area in which a specified Equinix asset is located.  | 
**ibx** | **str** | Alphanumeric identifier assigned to an Equinix International Business Exchange (IBX) data center in which a specified asset is located.  | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.location_read_model import LocationReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of LocationReadModel from a JSON string
location_read_model_instance = LocationReadModel.from_json(json)
# print the JSON string representation of the object
print(LocationReadModel.to_json())

# convert the object into a dict
location_read_model_dict = location_read_model_instance.to_dict()
# create an instance of LocationReadModel from a dict
location_read_model_from_dict = LocationReadModel.from_dict(location_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


