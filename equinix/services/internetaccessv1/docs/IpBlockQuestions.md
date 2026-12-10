# IpBlockQuestions


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**IpBlockQuestionsType**](IpBlockQuestionsType.md) |  | 
**answer** | [**IpBlockQuestionsAnswer**](IpBlockQuestionsAnswer.md) |  | 

## Example

```python
from equinix.services.internetaccessv1.models.ip_block_questions import IpBlockQuestions

# TODO update the JSON string below
json = "{}"
# create an instance of IpBlockQuestions from a JSON string
ip_block_questions_instance = IpBlockQuestions.from_json(json)
# print the JSON string representation of the object
print(IpBlockQuestions.to_json())

# convert the object into a dict
ip_block_questions_dict = ip_block_questions_instance.to_dict()
# create an instance of IpBlockQuestions from a dict
ip_block_questions_from_dict = IpBlockQuestions.from_dict(ip_block_questions_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


