# DeleteAccount200ResponseAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the account | [optional] 
**deleted** | **bool** | Indicates if the account was deleted | [optional] 
**archived** | **bool** | Indicates if the account was archived instead of deleted | [optional] 

## Example

```python
from openapi_client.models.delete_account200_response_account import DeleteAccount200ResponseAccount

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteAccount200ResponseAccount from a JSON string
delete_account200_response_account_instance = DeleteAccount200ResponseAccount.from_json(json)
# print the JSON string representation of the object
print(DeleteAccount200ResponseAccount.to_json())

# convert the object into a dict
delete_account200_response_account_dict = delete_account200_response_account_instance.to_dict()
# create an instance of DeleteAccount200ResponseAccount from a dict
delete_account200_response_account_from_dict = DeleteAccount200ResponseAccount.from_dict(delete_account200_response_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


