# ConnectionServicesDetailsInnerMediaTypesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | [**MediaTypes**](MediaTypes.md) |  | [optional] 
**protocol_types** | [**List[ConnectionServicesDetailsInnerMediaTypesInnerProtocolTypesInner]**](ConnectionServicesDetailsInnerMediaTypesInnerProtocolTypesInner.md) |  | [optional] 
**circuit_counts** | **List[int]** | Intra-Faciltiy Cable (IFC) circuit count options available for the respective connection service. E.g. If the &#39;circuitCount&#39; is empty, it means there are no available IFC circuits. If &#39;3,6&#39; appears in the circuit count, it means that the IFC circuits options available are 3 circuits and 6 circuits. | [optional] 

## Example

```python
from equinix.services.lookupv2.models.connection_services_details_inner_media_types_inner import ConnectionServicesDetailsInnerMediaTypesInner

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectionServicesDetailsInnerMediaTypesInner from a JSON string
connection_services_details_inner_media_types_inner_instance = ConnectionServicesDetailsInnerMediaTypesInner.from_json(json)
# print the JSON string representation of the object
print(ConnectionServicesDetailsInnerMediaTypesInner.to_json())

# convert the object into a dict
connection_services_details_inner_media_types_inner_dict = connection_services_details_inner_media_types_inner_instance.to_dict()
# create an instance of ConnectionServicesDetailsInnerMediaTypesInner from a dict
connection_services_details_inner_media_types_inner_from_dict = ConnectionServicesDetailsInnerMediaTypesInner.from_dict(connection_services_details_inner_media_types_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


