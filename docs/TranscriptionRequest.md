# TranscriptionRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**List[TranscriptionAudioInput]**](TranscriptionAudioInput.md) | The one recording to transcribe. | 
**metadata** | **Dict[str, object]** | Client-owned metadata returned unchanged with the task. | [optional] 
**model** | **str** | Model id returned by GET /v1/models, or omit / set to &#x60;auto&#x60; to let the gateway auto-route to a backend whose limits fit the request&#39;s input (modalities, dimensions, duration, ...). | [optional] 
**parameters** | [**TranscriptionParameters**](TranscriptionParameters.md) |  | [optional] 
**routing** | [**RoutingDirective**](RoutingDirective.md) |  | [optional] 

## Example

```python
from mmgateway.models.transcription_request import TranscriptionRequest

# TODO update the JSON string below
json = "{}"
# create an instance of TranscriptionRequest from a JSON string
transcription_request_instance = TranscriptionRequest.from_json(json)
# print the JSON string representation of the object
print(TranscriptionRequest.to_json())

# convert the object into a dict
transcription_request_dict = transcription_request_instance.to_dict()
# create an instance of TranscriptionRequest from a dict
transcription_request_from_dict = TranscriptionRequest.from_dict(transcription_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


