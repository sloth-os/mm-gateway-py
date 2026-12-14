# VoiceDesignRequest

Create a voice from a description: no recording of a real person, so no consent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**List[TextInput]**](TextInput.md) | The voice description, in text parts. | 
**metadata** | **Dict[str, object]** | Client-owned metadata returned unchanged with the task. | [optional] 
**model** | **str** | Model id returned by GET /v1/models, or omit / set to &#x60;auto&#x60; to let the gateway auto-route to a backend whose limits fit the request&#39;s input (modalities, dimensions, duration, ...). | [optional] 
**parameters** | [**VoiceDesignParameters**](VoiceDesignParameters.md) |  | 
**routing** | [**RoutingDirective**](RoutingDirective.md) |  | [optional] 

## Example

```python
from mmgateway.models.voice_design_request import VoiceDesignRequest

# TODO update the JSON string below
json = "{}"
# create an instance of VoiceDesignRequest from a JSON string
voice_design_request_instance = VoiceDesignRequest.from_json(json)
# print the JSON string representation of the object
print(VoiceDesignRequest.to_json())

# convert the object into a dict
voice_design_request_dict = voice_design_request_instance.to_dict()
# create an instance of VoiceDesignRequest from a dict
voice_design_request_from_dict = VoiceDesignRequest.from_dict(voice_design_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


