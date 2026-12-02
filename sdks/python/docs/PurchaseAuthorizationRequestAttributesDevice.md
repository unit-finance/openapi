# PurchaseAuthorizationRequestAttributesDevice

Device information associated with the transaction.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**consumer_device_ip_address** | **str** | The IP address of the consumer&#39;s device at the time of the transaction. | [optional] 

## Example

```python
from unit_finance_sdk.models.purchase_authorization_request_attributes_device import PurchaseAuthorizationRequestAttributesDevice

# TODO update the JSON string below
json = "{}"
# create an instance of PurchaseAuthorizationRequestAttributesDevice from a JSON string
purchase_authorization_request_attributes_device_instance = PurchaseAuthorizationRequestAttributesDevice.from_json(json)
# print the JSON string representation of the object
print(PurchaseAuthorizationRequestAttributesDevice.to_json())

# convert the object into a dict
purchase_authorization_request_attributes_device_dict = purchase_authorization_request_attributes_device_instance.to_dict()
# create an instance of PurchaseAuthorizationRequestAttributesDevice from a dict
purchase_authorization_request_attributes_device_from_dict = PurchaseAuthorizationRequestAttributesDevice.from_dict(purchase_authorization_request_attributes_device_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


