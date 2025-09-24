# BankAccountCommon

Represents common fields of a bank account as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Bank account type:  * &#x60;number&#x60; - Account number  * &#x60;iban&#x60; - IBAN  | [optional] [default to 'iban']
**number** | **str** | Bank account number. This field is required only when &#x60;type&#x60; is set to &#x60;number&#x60;. | [optional] 
**iban** | **str** | International Bank Account Number (IBAN). This field is required only when &#x60;type&#x60; is set to &#x60;iban&#x60;. | [optional] 
**bic** | **str** | Bank Identifier Code (BIC). This field is optional, and used only when &#x60;type&#x60; is set to &#x60;iban&#x60;. | [optional] 

## Example

```python
from openapi_client.models.bank_account_common import BankAccountCommon

# TODO update the JSON string below
json = "{}"
# create an instance of BankAccountCommon from a JSON string
bank_account_common_instance = BankAccountCommon.from_json(json)
# print the JSON string representation of the object
print(BankAccountCommon.to_json())

# convert the object into a dict
bank_account_common_dict = bank_account_common_instance.to_dict()
# create an instance of BankAccountCommon from a dict
bank_account_common_from_dict = BankAccountCommon.from_dict(bank_account_common_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


