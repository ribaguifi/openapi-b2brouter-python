# CardAccountUpdate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | A unique identifier for this CardAccount across all the system. | [optional] 
**account_number** | **str** | The Primary Account Number (PAN) of the card used for payment. In accordance with card payments security standards,  an invoice should never include a full card primary account number.  At the moment PCI Security Standards Council has defined that the first 6 digits and last 4 digits  are the maximum number of digits to be shown. ID: &#x60;BT-87&#x60;  | [optional] 
**holder_name** | **str** | The name of the payment card holder. ID: &#x60;BT-88&#x60;  | [optional] 
**network** | **str** | Card Network identifier, such as VISA, American Express, Master Card. | [optional] 
**destroy** | **int** | Deletes the card account of the invoice  To delete the card account, set this field to &#x60;1&#x60;. If set to &#x60;0&#x60; or null, no action is taken.  | [optional] 

## Example

```python
from openapi_client.models.card_account_update import CardAccountUpdate

# TODO update the JSON string below
json = "{}"
# create an instance of CardAccountUpdate from a JSON string
card_account_update_instance = CardAccountUpdate.from_json(json)
# print the JSON string representation of the object
print(CardAccountUpdate.to_json())

# convert the object into a dict
card_account_update_dict = card_account_update_instance.to_dict()
# create an instance of CardAccountUpdate from a dict
card_account_update_from_dict = CardAccountUpdate.from_dict(card_account_update_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


