# FieldDefinition

Defines the expected structure, data type, and validation rules for a field in the request payload associated with a ticket code. Field definitions can be nested recursively to describe fields within objects and elements within arrays. The applicable fields and validation rules may vary by ticket code. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data_type** | [**FieldDefinitionDataType**](FieldDefinitionDataType.md) |  | 
**field_description** | **str** | Explains the expected input for the field. | 
**required** | **bool** | Indicates whether this field is required in the request payload. | 
**format** | **str** | Specifies the expected format or validation rule for the field. | [optional] 
**min_length** | **int** | Minimum number of characters allowed for a string field. | [optional] 
**max_length** | **int** | Maximum number of characters allowed for a string field. | [optional] 
**allowed_values** | **List[str]** | List of values accepted for the field, when the field is restricted to a predefined set of values. | [optional] 
**constraints** | **Dict[str, object]** | Additional validation rules for the field. The applicable constraints depend on the field and may include rules such as minItems, maxItems, maxItemsBy, oneOf, or contains. | [optional] 
**items** | [**FieldDefinition**](FieldDefinition.md) |  | [optional] 
**fields** | [**Dict[str, FieldDefinition]**](FieldDefinition.md) | Defines the nested fields of an object. Each property name represents a field in the object and its value contains the corresponding field definition. | [optional] 

## Example

```python
from equinix.services.supportv2.models.field_definition import FieldDefinition

# TODO update the JSON string below
json = "{}"
# create an instance of FieldDefinition from a JSON string
field_definition_instance = FieldDefinition.from_json(json)
# print the JSON string representation of the object
print(FieldDefinition.to_json())

# convert the object into a dict
field_definition_dict = field_definition_instance.to_dict()
# create an instance of FieldDefinition from a dict
field_definition_from_dict = FieldDefinition.from_dict(field_definition_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


