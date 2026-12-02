

# PurchaseAuthorizationRequestAttributesCardVerificationData

Verification data captured at the time of authorization.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**verificationMethod** | **String** | The verification method used, one of: Address, CVV2, AddressAndCVV2. |  [optional] |
|**cardholderVerificationMethod** | **String** | Single-character Visa cardholder verification method code. |  [optional] |
|**avsResult** | **String** | Address Verification Service (AVS) result. Single character: A (street matches, zip does not), N (no match), R (retry), U (unable to verify), Y (full match), Z (zip matches, street does not). |  [optional] |
|**cvv2Result** | **String** | Card Verification Value 2 (CVV2) result. Single character: M (match), N (no match), P (not performed), S (system error), U (unable to verify). |  [optional] |



