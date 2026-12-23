# VerifyResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**otp_id** | **UUID** |  | 
**status** | [**Status**](Status.md) | An OTP that was not verified before expires_at reads expired. | 
**matched** | **bool** | Whether the submitted code matched. | 
**attempts_remaining** | **int** | Verify attempts left on this OTP, so you can warn before the last one. Null once the OTP is resolved. | 

## Example

```python
from otp_sdk.models.verify_response import VerifyResponse

# TODO update the JSON string below
json = "{}"
# create an instance of VerifyResponse from a JSON string
verify_response_instance = VerifyResponse.from_json(json)
# print the JSON string representation of the object
print(VerifyResponse.to_json())

# convert the object into a dict
verify_response_dict = verify_response_instance.to_dict()
# create an instance of VerifyResponse from a dict
verify_response_from_dict = VerifyResponse.from_dict(verify_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


