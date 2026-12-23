# SendRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recipient** | **str** | Phone number (E.164) or email address to deliver the OTP to. | 
**locale** | **str** | BCP-47 locale for the message template; falls back to the app default. | [optional] 
**client_ip** | **str** | IP address of the end user who triggered this OTP (IPv4 or IPv6). Strongly recommended: requests without it share a much tighter per-app rate limit, and it feeds abuse protection for your own traffic. Private/reserved addresses count as absent. | [optional] 
**channel** | [**Channel**](Channel.md) | Pins the send to one channel. Omit it or send null to let your routing choose (recommended). A pinned OTP is never moved to another channel by the automatic escalation, including an unclicked WhatsApp link. A channel that is not enabled for your app and the recipient&#39;s country answers 409, and no other channel is tried. A resend without channel advances along your routing order even when the send was pinned, so send channel again on each resend to stay on it. | [optional] 

## Example

```python
from otp_sdk.models.send_request import SendRequest

# TODO update the JSON string below
json = "{}"
# create an instance of SendRequest from a JSON string
send_request_instance = SendRequest.from_json(json)
# print the JSON string representation of the object
print(SendRequest.to_json())

# convert the object into a dict
send_request_dict = send_request_instance.to_dict()
# create an instance of SendRequest from a dict
send_request_from_dict = SendRequest.from_dict(send_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


