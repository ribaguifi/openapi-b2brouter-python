# UnarchiveAccount200ResponseAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the account | [optional] 
**unarchived** | **bool** | Indicates if the account was unarchived | [optional] 

## Example

```python
from openapi_client.models.unarchive_account200_response_account import UnarchiveAccount200ResponseAccount

# TODO update the JSON string below
json = "{}"
# create an instance of UnarchiveAccount200ResponseAccount from a JSON string
unarchive_account200_response_account_instance = UnarchiveAccount200ResponseAccount.from_json(json)
# print the JSON string representation of the object
print(UnarchiveAccount200ResponseAccount.to_json())

# convert the object into a dict
unarchive_account200_response_account_dict = unarchive_account200_response_account_instance.to_dict()
# create an instance of UnarchiveAccount200ResponseAccount from a dict
unarchive_account200_response_account_from_dict = UnarchiveAccount200ResponseAccount.from_dict(unarchive_account200_response_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


