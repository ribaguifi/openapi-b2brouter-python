# UploadAccountLogo200ResponseAccount


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | ID of the account | [optional] 
**has_logo** | **bool** | Indicates if the account has a logo | [optional] 

## Example

```python
from openapi_client.models.upload_account_logo200_response_account import UploadAccountLogo200ResponseAccount

# TODO update the JSON string below
json = "{}"
# create an instance of UploadAccountLogo200ResponseAccount from a JSON string
upload_account_logo200_response_account_instance = UploadAccountLogo200ResponseAccount.from_json(json)
# print the JSON string representation of the object
print(UploadAccountLogo200ResponseAccount.to_json())

# convert the object into a dict
upload_account_logo200_response_account_dict = upload_account_logo200_response_account_instance.to_dict()
# create an instance of UploadAccountLogo200ResponseAccount from a dict
upload_account_logo200_response_account_from_dict = UploadAccountLogo200ResponseAccount.from_dict(upload_account_logo200_response_account_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


