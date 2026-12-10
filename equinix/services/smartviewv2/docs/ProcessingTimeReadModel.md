# ProcessingTimeReadModel


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**edge_collected_on** | **datetime** | when tag reading was collected on source | [optional] 
**tag_calculation_job_processed_on** | **datetime** | when tag reading was processed by tag-calculation rtp | [optional] 
**processing_start_on** | **datetime** | when tag reading was accepted by alert rtp | [optional] 
**processing_end_on** | **datetime** | when tag reading was processed by alert rtp | [optional] 
**published_on** | **datetime** | when tag reading was published by alert rtp | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.processing_time_read_model import ProcessingTimeReadModel

# TODO update the JSON string below
json = "{}"
# create an instance of ProcessingTimeReadModel from a JSON string
processing_time_read_model_instance = ProcessingTimeReadModel.from_json(json)
# print the JSON string representation of the object
print(ProcessingTimeReadModel.to_json())

# convert the object into a dict
processing_time_read_model_dict = processing_time_read_model_instance.to_dict()
# create an instance of ProcessingTimeReadModel from a dict
processing_time_read_model_from_dict = ProcessingTimeReadModel.from_dict(processing_time_read_model_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


