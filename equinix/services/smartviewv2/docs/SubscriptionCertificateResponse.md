# SubscriptionCertificateResponse

Subscription Certificate Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_type** | [**GetCertificateChannelTypeParameter**](GetCertificateChannelTypeParameter.md) |  | [optional] 
**certificate_base64** | **bytearray** | Base64-encoded certificate | [optional] 
**expiry_date** | **datetime** | The date and time when the certificate expires. | [optional] 

## Example

```python
from equinix.services.smartviewv2.models.subscription_certificate_response import SubscriptionCertificateResponse

# TODO update the JSON string below
json = "{}"
# create an instance of SubscriptionCertificateResponse from a JSON string
subscription_certificate_response_instance = SubscriptionCertificateResponse.from_json(json)
# print the JSON string representation of the object
print(SubscriptionCertificateResponse.to_json())

# convert the object into a dict
subscription_certificate_response_dict = subscription_certificate_response_instance.to_dict()
# create an instance of SubscriptionCertificateResponse from a dict
subscription_certificate_response_from_dict = SubscriptionCertificateResponse.from_dict(subscription_certificate_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


