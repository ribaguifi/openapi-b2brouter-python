# PutAccountRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account** | [**Account**](Account.md) |  | 

## Example

```python
from openapi_client.models.put_account_request import PutAccountRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PutAccountRequest from a JSON string
put_account_request_instance = PutAccountRequest.from_json(json)
# print the JSON string representation of the object
print(PutAccountRequest.to_json())

# convert the object into a dict
put_account_request_dict = put_account_request_instance.to_dict()
# create an instance of PutAccountRequest from a dict
put_account_request_from_dict = PutAccountRequest.from_dict(put_account_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


