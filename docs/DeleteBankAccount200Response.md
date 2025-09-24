# DeleteBankAccount200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bank_account** | [**DeleteBankAccount200ResponseBankAccount**](DeleteBankAccount200ResponseBankAccount.md) |  | [optional] 

## Example

```python
from openapi_client.models.delete_bank_account200_response import DeleteBankAccount200Response

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteBankAccount200Response from a JSON string
delete_bank_account200_response_instance = DeleteBankAccount200Response.from_json(json)
# print the JSON string representation of the object
print(DeleteBankAccount200Response.to_json())

# convert the object into a dict
delete_bank_account200_response_dict = delete_bank_account200_response_instance.to_dict()
# create an instance of DeleteBankAccount200Response from a dict
delete_bank_account200_response_from_dict = DeleteBankAccount200Response.from_dict(delete_bank_account200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


