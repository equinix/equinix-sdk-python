# SingleCaseResponseV2Location

Location details of the case.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ibx** | **List[str]** | IBX location(s). | [optional] 

## Example

```python
from equinix.services.supportv2.models.single_case_response_v2_location import SingleCaseResponseV2Location

# TODO update the JSON string below
json = "{}"
# create an instance of SingleCaseResponseV2Location from a JSON string
single_case_response_v2_location_instance = SingleCaseResponseV2Location.from_json(json)
# print the JSON string representation of the object
print(SingleCaseResponseV2Location.to_json())

# convert the object into a dict
single_case_response_v2_location_dict = single_case_response_v2_location_instance.to_dict()
# create an instance of SingleCaseResponseV2Location from a dict
single_case_response_v2_location_from_dict = SingleCaseResponseV2Location.from_dict(single_case_response_v2_location_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


