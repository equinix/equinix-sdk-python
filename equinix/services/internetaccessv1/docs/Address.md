# Address


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**address1** | **str** | Address Line 1 | 
**address2** | **str** | Address Line 2 | [optional] 
**city** | **str** | City name | [optional] 
**country_code** | **str** | Country code | [optional] 
**country** | **str** | Country name | [optional] 
**zip_code** | **str** | Zip code | [optional] 

## Example

```python
from equinix.services.internetaccessv1.models.address import Address

# TODO update the JSON string below
json = "{}"
# create an instance of Address from a JSON string
address_instance = Address.from_json(json)
# print the JSON string representation of the object
print(Address.to_json())

# convert the object into a dict
address_dict = address_instance.to_dict()
# create an instance of Address from a dict
address_from_dict = Address.from_dict(address_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


