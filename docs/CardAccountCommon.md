# CardAccountCommon

Represents common fields of a card account as an object. A group of business terms providing information about card used for payment contemporaneous with invoice issuance. 

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **int** | A unique identifier for this CardAccount across all the system. | [optional] [readonly] 
**account_number** | **str** | The Primary Account Number (PAN) of the card used for payment. In accordance with card payments security standards,  an invoice should never include a full card primary account number.  At the moment PCI Security Standards Council has defined that the first 6 digits and last 4 digits  are the maximum number of digits to be shown. ID: &#x60;BT-87&#x60;  | [optional] 
**holder_name** | **str** | The name of the payment card holder. ID: &#x60;BT-88&#x60;  | [optional] 
**network** | **str** | Card Network identifier, such as VISA, American Express, Master Card. | [optional] 

## Example

```python
from openapi_client.models.card_account_common import CardAccountCommon

# TODO update the JSON string below
json = "{}"
# create an instance of CardAccountCommon from a JSON string
card_account_common_instance = CardAccountCommon.from_json(json)
# print the JSON string representation of the object
print(CardAccountCommon.to_json())

# convert the object into a dict
card_account_common_dict = card_account_common_instance.to_dict()
# create an instance of CardAccountCommon from a dict
card_account_common_from_dict = CardAccountCommon.from_dict(card_account_common_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


