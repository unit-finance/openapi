

# ListStopPayments200ResponseDataInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**type** | [**TypeEnum**](#TypeEnum) |  |  |
|**id** | **String** |  |  |
|**attributes** | [**ACHStopPaymentAttributes**](ACHStopPaymentAttributes.md) |  |  |
|**relationships** | [**AccountEndOfDayRelationships**](AccountEndOfDayRelationships.md) |  |  [optional] |



## Enum: TypeEnum

| Name | Value |
|---- | -----|
| CHECK_STOP_PAYMENT | &quot;checkStopPayment&quot; |
| STOP_PAYMENT | &quot;stopPayment&quot; |
| ACH_STOP_PAYMENT | &quot;achStopPayment&quot; |



