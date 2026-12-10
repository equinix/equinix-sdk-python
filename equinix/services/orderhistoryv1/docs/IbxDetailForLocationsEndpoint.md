# IbxDetailForLocationsEndpoint


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Ibx Code | [optional] 
**metro** | **str** | Metro code where ibx is located | [optional] 
**region** | **str** | Region where ibx is located | [optional] 
**country** | **str** | Country where ibx is located | [optional] 
**city** | **str** | City where ibx is located | [optional] 
**state** | **str** | State where ibx is located | [optional] 
**address** | **str** | Address of the ibx | [optional] 
**postal_code** | **str** | Postal code of ibx location | [optional] 

## Example

```python
from equinix.services.orderhistoryv1.models.ibx_detail_for_locations_endpoint import IbxDetailForLocationsEndpoint

# TODO update the JSON string below
json = "{}"
# create an instance of IbxDetailForLocationsEndpoint from a JSON string
ibx_detail_for_locations_endpoint_instance = IbxDetailForLocationsEndpoint.from_json(json)
# print the JSON string representation of the object
print(IbxDetailForLocationsEndpoint.to_json())

# convert the object into a dict
ibx_detail_for_locations_endpoint_dict = ibx_detail_for_locations_endpoint_instance.to_dict()
# create an instance of IbxDetailForLocationsEndpoint from a dict
ibx_detail_for_locations_endpoint_from_dict = IbxDetailForLocationsEndpoint.from_dict(ibx_detail_for_locations_endpoint_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


