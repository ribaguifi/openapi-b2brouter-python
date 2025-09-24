# BankAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **str** | Bank account type:  * &#x60;number&#x60; - Account number  * &#x60;iban&#x60; - IBAN  | [default to 'iban']
**number** | **str** | Bank account number. This field is required only when &#x60;type&#x60; is set to &#x60;number&#x60;. | [optional] 
**iban** | **str** | International Bank Account Number (IBAN). This field is required only when &#x60;type&#x60; is set to &#x60;iban&#x60;. | [optional] 
**bic** | **str** | Bank Identifier Code (BIC). This field is optional, and used only when &#x60;type&#x60; is set to &#x60;iban&#x60;. | [optional] 
**id** | **int** | Internal ID | [optional] [readonly] 
**name** | **str** | Name | [optional] 
**sufix** | **int** | Sufix for the bank account | [optional] 
**address** | **str** | Address | [optional] 
**city** | **str** | City | [optional] 
**province** | **str** | Province | [optional] 
**postalcode** | **str** | Postal Code | [optional] 
**country** | **str** | Country. Use ISO 3166-1 alpha-2 country codes. | [optional] 
**created_at** | **datetime** | Date and time when the bank account record was created | [optional] [readonly] 
**updated_at** | **datetime** | Date and time when the bank account record was last updated | [optional] [readonly] 

## Example

```python
from openapi_client.models.bank_account import BankAccount

# TODO update the JSON string below
json = "{}"
# create an instance of BankAccount from a JSON string
bank_account_instance = BankAccount.from_json(json)
# print the JSON string representation of the object
print(BankAccount.to_json())

# convert the object into a dict
bank_account_dict = bank_account_instance.to_dict()
# create an instance of BankAccount from a dict
bank_account_from_dict = BankAccount.from_dict(bank_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


