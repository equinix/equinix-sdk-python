# ConnectionInternalAdditionalFields


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**network_interface** | [**NetworkInterface**](NetworkInterface.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.connection_internal_additional_fields import ConnectionInternalAdditionalFields

# TODO update the JSON string below
json = "{}"
# create an instance of ConnectionInternalAdditionalFields from a JSON string
connection_internal_additional_fields_instance = ConnectionInternalAdditionalFields.from_json(json)
# print the JSON string representation of the object
print(ConnectionInternalAdditionalFields.to_json())

# convert the object into a dict
connection_internal_additional_fields_dict = connection_internal_additional_fields_instance.to_dict()
# create an instance of ConnectionInternalAdditionalFields from a dict
connection_internal_additional_fields_from_dict = ConnectionInternalAdditionalFields.from_dict(connection_internal_additional_fields_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


