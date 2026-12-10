# RequestSchemaResponse

The resolved request payload schema for one ticket code. `schema` is a map of field name to FieldDefinition; `example` is one full sample request body matching that schema. Both the set of fields and their sample values vary by ticket code — this structure is generic across all codes, but its content is not. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | Ticket code, e.g. \&quot;0000-0000\&quot;. | 
**var_schema** | [**Dict[str, FieldDefinition]**](FieldDefinition.md) | Provides the request payload schema for the ticket code, including available fields, required flags, and any applicable constraints. The fields and their requirements vary by ticket code. The returned value is the source of truth. | 
**example** | **Dict[str, object]** | Illustrative sample request payload for the ticket code. The fields and values vary by ticket code and are provided as a guide only. | 

## Example

```python
from equinix.services.supportv2.models.request_schema_response import RequestSchemaResponse

# TODO update the JSON string below
json = "{}"
# create an instance of RequestSchemaResponse from a JSON string
request_schema_response_instance = RequestSchemaResponse.from_json(json)
# print the JSON string representation of the object
print(RequestSchemaResponse.to_json())

# convert the object into a dict
request_schema_response_dict = request_schema_response_instance.to_dict()
# create an instance of RequestSchemaResponse from a dict
request_schema_response_from_dict = RequestSchemaResponse.from_dict(request_schema_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


