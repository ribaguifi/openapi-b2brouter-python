# TransactionsEdocsync


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transactions_count** | **int** | The transactions the account has made during the current period | [optional] [readonly] 
**transactions_count_previous_period** | **int** | The transactions the account has made in the past period | [optional] [readonly] 
**transactions_limit** | **int** | The number of transactions available for the current product | [optional] [readonly] 

## Example

```python
from openapi_client.models.transactions_edocsync import TransactionsEdocsync

# TODO update the JSON string below
json = "{}"
# create an instance of TransactionsEdocsync from a JSON string
transactions_edocsync_instance = TransactionsEdocsync.from_json(json)
# print the JSON string representation of the object
print(TransactionsEdocsync.to_json())

# convert the object into a dict
transactions_edocsync_dict = transactions_edocsync_instance.to_dict()
# create an instance of TransactionsEdocsync from a dict
transactions_edocsync_from_dict = TransactionsEdocsync.from_dict(transactions_edocsync_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


