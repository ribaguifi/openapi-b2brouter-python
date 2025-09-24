# DeleteBankAccount200ResponseBankAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | Bank account ID | [optional] 
**deleted** | **bool** | Indicates if the bank account was deleted | [optional] 

## Example

```python
from openapi_client.models.delete_bank_account200_response_bank_account import DeleteBankAccount200ResponseBankAccount

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteBankAccount200ResponseBankAccount from a JSON string
delete_bank_account200_response_bank_account_instance = DeleteBankAccount200ResponseBankAccount.from_json(json)
# print the JSON string representation of the object
print(DeleteBankAccount200ResponseBankAccount.to_json())

# convert the object into a dict
delete_bank_account200_response_bank_account_dict = delete_bank_account200_response_bank_account_instance.to_dict()
# create an instance of DeleteBankAccount200ResponseBankAccount from a dict
delete_bank_account200_response_bank_account_from_dict = DeleteBankAccount200ResponseBankAccount.from_dict(delete_bank_account200_response_bank_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


