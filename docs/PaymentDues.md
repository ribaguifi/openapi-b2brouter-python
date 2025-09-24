# PaymentDues

Represents a payment due as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**due_date** | **date** |  | [optional] 
**amount** | **float** |  | [optional] 

## Example

```python
from openapi_client.models.payment_dues import PaymentDues

# TODO update the JSON string below
json = "{}"
# create an instance of PaymentDues from a JSON string
payment_dues_instance = PaymentDues.from_json(json)
# print the JSON string representation of the object
print(PaymentDues.to_json())

# convert the object into a dict
payment_dues_dict = payment_dues_instance.to_dict()
# create an instance of PaymentDues from a dict
payment_dues_from_dict = PaymentDues.from_dict(payment_dues_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


