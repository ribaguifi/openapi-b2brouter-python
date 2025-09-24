# ImportLedger201ResponseLedger


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | The ID of the ledger. | [optional] 
**type** | **str** | The type of the ledger. | [optional] 
**state** | **str** | The state of the ledger. | [optional] 

## Example

```python
from openapi_client.models.import_ledger201_response_ledger import ImportLedger201ResponseLedger

# TODO update the JSON string below
json = "{}"
# create an instance of ImportLedger201ResponseLedger from a JSON string
import_ledger201_response_ledger_instance = ImportLedger201ResponseLedger.from_json(json)
# print the JSON string representation of the object
print(ImportLedger201ResponseLedger.to_json())

# convert the object into a dict
import_ledger201_response_ledger_dict = import_ledger201_response_ledger_instance.to_dict()
# create an instance of ImportLedger201ResponseLedger from a dict
import_ledger201_response_ledger_from_dict = ImportLedger201ResponseLedger.from_dict(import_ledger201_response_ledger_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


