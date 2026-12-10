# PriorAdjustmentInfo


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transaction_id** | **str** | Original invoice number which credit memo is applicable to. In some cases, this may include multiple documents consisting of credit memos and invoices. | [optional] 
**total_amount** | **float** | Original invoice value. This is only applicable to credit memo. | [optional] 
**transaction_date** | **str** | Original invoice date in YYYY-MM-DD. This is only applicable to credit memo. | [optional] 

## Example

```python
from equinix.services.billingv2.models.prior_adjustment_info import PriorAdjustmentInfo

# TODO update the JSON string below
json = "{}"
# create an instance of PriorAdjustmentInfo from a JSON string
prior_adjustment_info_instance = PriorAdjustmentInfo.from_json(json)
# print the JSON string representation of the object
print(PriorAdjustmentInfo.to_json())

# convert the object into a dict
prior_adjustment_info_dict = prior_adjustment_info_instance.to_dict()
# create an instance of PriorAdjustmentInfo from a dict
prior_adjustment_info_from_dict = PriorAdjustmentInfo.from_dict(prior_adjustment_info_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


