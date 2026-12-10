# PduConfig


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**model** | **str** | Model Code | 

## Example

```python
from equinix.services.securecabinetv1.models.pdu_config import PduConfig

# TODO update the JSON string below
json = "{}"
# create an instance of PduConfig from a JSON string
pdu_config_instance = PduConfig.from_json(json)
# print the JSON string representation of the object
print(PduConfig.to_json())

# convert the object into a dict
pdu_config_dict = pdu_config_instance.to_dict()
# create an instance of PduConfig from a dict
pdu_config_from_dict = PduConfig.from_dict(pdu_config_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


