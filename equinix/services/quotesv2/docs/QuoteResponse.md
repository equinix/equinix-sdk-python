# QuoteResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quote_id** | **str** | Equinix quote ID.  | [optional] 
**account_name** | **str** | Customer account name | [optional] 
**account_number** | **str** | Customer account number | [optional] 
**quote_request_type** | [**QuoteResponseBaseQuoteRequestType**](QuoteResponseBaseQuoteRequestType.md) |  | [optional] 
**contacts** | [**List[Contacts]**](Contacts.md) | The related party(ies) that are associated to the quote. | [optional] 
**status** | [**QuoteResponseBaseStatus**](QuoteResponseBaseStatus.md) |  | [optional] 
**created_date_time** | **datetime** | The quote created date and time in UTC timezone. | [optional] 
**updated_date_time** | **datetime** | The quote updated date and time in UTC timezone. | [optional] 
**expiration_date_time** | **datetime** | The quote expiration date and time in UTC timezone. Quote will be invalid when &#x60;expirationDateTime&#x60; has passed. | [optional] 
**channel** | [**QuoteResponseBaseChannel**](QuoteResponseBaseChannel.md) |  | [optional] 
**sub_channel** | [**QuoteResponseBaseSubChannel**](QuoteResponseBaseSubChannel.md) |  | [optional] 
**customer_reference_id** | **str** | Customer Reference Number / External Reference Number | [optional] 
**agreement_number** | **str** | Quote agreement number | [optional] 
**currency_code** | [**QuoteResponseBaseCurrencyCode**](QuoteResponseBaseCurrencyCode.md) |  | [optional] 
**terms_of_use** | [**List[TermsOfUseDetails]**](TermsOfUseDetails.md) | Terms and conditions of quote such as initial term, renewal period and non-renewal notice.  | [optional] 
**total_pricing** | [**List[PricingDetails]**](PricingDetails.md) | Pricing details of grand total price | [optional] 
**version_number** | **str** | Version number will be updated when quote is revised | [optional] 
**details** | [**List[QuoteDetails]**](QuoteDetails.md) | Quote details of line items | [optional] 

## Example

```python
from equinix.services.quotesv2.models.quote_response import QuoteResponse

# TODO update the JSON string below
json = "{}"
# create an instance of QuoteResponse from a JSON string
quote_response_instance = QuoteResponse.from_json(json)
# print the JSON string representation of the object
print(QuoteResponse.to_json())

# convert the object into a dict
quote_response_dict = quote_response_instance.to_dict()
# create an instance of QuoteResponse from a dict
quote_response_from_dict = QuoteResponse.from_dict(quote_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


