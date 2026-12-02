# AtmAuthorizationRequestAttributes


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**created_at** | **datetime** | The date the authorization request was created. | 
**amount** | **int** | The amount (cents) of the authorization request. | 
**status** | **str** | The status of the authorization request. Either Pending, Approved or Declined. | 
**partial_approval_allowed** | **bool** | Indicates whether the authorization request supports partial amount approval. | 
**approved_amount** | **int** | The amount (cents) that was approved. Available only when status is Approved. | [optional] 
**decline_reason** | **str** | The reason the authorization request was declined. One of AccountClosed, CardExceedsAmountLimit, DoNotHonor, InsufficientFunds, InvalidMerchant, ReferToCardIssuer, RestrictedCard, Timeout, TransactionNotPermittedToCardholder. Available only when status is Declined | [optional] 
**direction** | **str** | The direction in which the funds flow (either Debit or Credit). | 
**atm_name** | **str** | The name of the ATM. | 
**atm_location** | **str** | The location (city, state, etc.) of the ATM. | [optional] 
**surcharge** | **float** | The surcharge fee (cents) for the transaction. | 
**international_service_fee** | **float** | The fee (cents) for international transactions. May be null. | [optional] 
**card_network** | **str** | The card network used, one of: Visa, Interlink, Accel, Allpoint, Other. | [optional] 
**tags** | **Dict[str, object]** | See Tags. | [optional] 
**currency_conversion** | [**CurrencyConversionType**](CurrencyConversionType.md) | When original currency for transaction is not USD. | [optional] 
**is_international** | **bool** | Indicates whether the transaction is international. | [optional] 
**outcome** | **str** | What your programmatic integration produced when the request reached a terminal decision. See Understanding authorization decisions. | [optional] 

## Example

```python
from unit_finance_sdk.models.atm_authorization_request_attributes import AtmAuthorizationRequestAttributes

# TODO update the JSON string below
json = "{}"
# create an instance of AtmAuthorizationRequestAttributes from a JSON string
atm_authorization_request_attributes_instance = AtmAuthorizationRequestAttributes.from_json(json)
# print the JSON string representation of the object
print(AtmAuthorizationRequestAttributes.to_json())

# convert the object into a dict
atm_authorization_request_attributes_dict = atm_authorization_request_attributes_instance.to_dict()
# create an instance of AtmAuthorizationRequestAttributes from a dict
atm_authorization_request_attributes_from_dict = AtmAuthorizationRequestAttributes.from_dict(atm_authorization_request_attributes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


