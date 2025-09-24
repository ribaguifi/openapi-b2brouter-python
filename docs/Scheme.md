# Scheme

Represents a scheme as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**country** | **str** |  | [optional] 
**eas** | **bool** | Indicates whether the scheme is valid for PEPPOL identifiers (EAS - Endpoint Address Scheme). Used, for example, when publishing a PEPPOL participant. | [optional] 
**icd** | **bool** | Indicates whether the scheme belongs to the ICD (International Code Designator) list. Relevant for schemes such as GLN, DUNS, and other internationally standardized identifiers. | [optional] 
**taxcode** | **bool** | Indicates whether the scheme represents a tax identification code, such as a VAT number or national tax ID. Useful for validating company registration and fiscal data. | [optional] 

## Example

```python
from openapi_client.models.scheme import Scheme

# TODO update the JSON string below
json = "{}"
# create an instance of Scheme from a JSON string
scheme_instance = Scheme.from_json(json)
# print the JSON string representation of the object
print(Scheme.to_json())

# convert the object into a dict
scheme_dict = scheme_instance.to_dict()
# create an instance of Scheme from a dict
scheme_from_dict = Scheme.from_dict(scheme_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


