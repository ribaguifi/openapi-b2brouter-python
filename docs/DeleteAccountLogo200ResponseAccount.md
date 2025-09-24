# DeleteAccountLogo200ResponseAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the account | [optional] 
**has_logo** | **bool** | Indicates if the account has a logo. | [optional] 

## Example

```python
from openapi_client.models.delete_account_logo200_response_account import DeleteAccountLogo200ResponseAccount

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteAccountLogo200ResponseAccount from a JSON string
delete_account_logo200_response_account_instance = DeleteAccountLogo200ResponseAccount.from_json(json)
# print the JSON string representation of the object
print(DeleteAccountLogo200ResponseAccount.to_json())

# convert the object into a dict
delete_account_logo200_response_account_dict = delete_account_logo200_response_account_instance.to_dict()
# create an instance of DeleteAccountLogo200ResponseAccount from a dict
delete_account_logo200_response_account_from_dict = DeleteAccountLogo200ResponseAccount.from_dict(delete_account_logo200_response_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


