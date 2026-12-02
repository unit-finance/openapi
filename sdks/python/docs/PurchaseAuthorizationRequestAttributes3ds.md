# PurchaseAuthorizationRequestAttributes3ds

3-D Secure (3DS) data for the transaction.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**var_3ds_indicator** | **str** | Single-character Visa 3DS transaction-level indicator from the risk data field. | [optional] 
**cavv_type** | **str** | Cardholder Authentication Verification Value (CAVV) type code. | [optional] 

## Example

```python
from unit_finance_sdk.models.purchase_authorization_request_attributes3ds import PurchaseAuthorizationRequestAttributes3ds

# TODO update the JSON string below
json = "{}"
# create an instance of PurchaseAuthorizationRequestAttributes3ds from a JSON string
purchase_authorization_request_attributes3ds_instance = PurchaseAuthorizationRequestAttributes3ds.from_json(json)
# print the JSON string representation of the object
print(PurchaseAuthorizationRequestAttributes3ds.to_json())

# convert the object into a dict
purchase_authorization_request_attributes3ds_dict = purchase_authorization_request_attributes3ds_instance.to_dict()
# create an instance of PurchaseAuthorizationRequestAttributes3ds from a dict
purchase_authorization_request_attributes3ds_from_dict = PurchaseAuthorizationRequestAttributes3ds.from_dict(purchase_authorization_request_attributes3ds_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


