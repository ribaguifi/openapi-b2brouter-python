# GetBankAccounts200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_accounts** | [**List[BankAccount]**](BankAccount.md) |  | [optional] 
**total_count** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.get_bank_accounts200_response import GetBankAccounts200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetBankAccounts200Response from a JSON string
get_bank_accounts200_response_instance = GetBankAccounts200Response.from_json(json)
# print the JSON string representation of the object
print(GetBankAccounts200Response.to_json())

# convert the object into a dict
get_bank_accounts200_response_dict = get_bank_accounts200_response_instance.to_dict()
# create an instance of GetBankAccounts200Response from a dict
get_bank_accounts200_response_from_dict = GetBankAccounts200Response.from_dict(get_bank_accounts200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


