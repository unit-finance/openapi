# PurchaseAuthorizationRequestAttributesCardVerificationData

Verification data captured at the time of authorization.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verification_method** | **str** | The verification method used, one of: Address, CVV2, AddressAndCVV2. | [optional] 
**cardholder_verification_method** | **str** | Single-character Visa cardholder verification method code. | [optional] 
**avs_result** | **str** | Address Verification Service (AVS) result. Single character: A (street matches, zip does not), N (no match), R (retry), U (unable to verify), Y (full match), Z (zip matches, street does not). | [optional] 
**cvv2_result** | **str** | Card Verification Value 2 (CVV2) result. Single character: M (match), N (no match), P (not performed), S (system error), U (unable to verify). | [optional] 

## Example

```python
from unit_finance_sdk.models.purchase_authorization_request_attributes_card_verification_data import PurchaseAuthorizationRequestAttributesCardVerificationData

# TODO update the JSON string below
json = "{}"
# create an instance of PurchaseAuthorizationRequestAttributesCardVerificationData from a JSON string
purchase_authorization_request_attributes_card_verification_data_instance = PurchaseAuthorizationRequestAttributesCardVerificationData.from_json(json)
# print the JSON string representation of the object
print(PurchaseAuthorizationRequestAttributesCardVerificationData.to_json())

# convert the object into a dict
purchase_authorization_request_attributes_card_verification_data_dict = purchase_authorization_request_attributes_card_verification_data_instance.to_dict()
# create an instance of PurchaseAuthorizationRequestAttributesCardVerificationData from a dict
purchase_authorization_request_attributes_card_verification_data_from_dict = PurchaseAuthorizationRequestAttributesCardVerificationData.from_dict(purchase_authorization_request_attributes_card_verification_data_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


