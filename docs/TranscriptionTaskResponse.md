# TranscriptionTaskResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**completed_at** | **datetime** |  | [optional] 
**created_at** | **datetime** |  | 
**error** | [**TaskError**](TaskError.md) |  | [optional] 
**id** | **str** |  | 
**links** | [**ResourceLinks**](ResourceLinks.md) |  | 
**metadata** | **Dict[str, object]** |  | [optional] 
**model** | **str** |  | 
**object** | **str** |  | [optional] [default to 'transcription']
**outputs** | [**List[TranscriptionOutput]**](TranscriptionOutput.md) |  | [optional] 
**routing** | [**RoutingInfo**](RoutingInfo.md) |  | [optional] 
**status** | **str** |  | 
**usage** | [**Usage**](Usage.md) |  | [optional] 

## Example

```python
from mmgateway.models.transcription_task_response import TranscriptionTaskResponse

# TODO update the JSON string below
json = "{}"
# create an instance of TranscriptionTaskResponse from a JSON string
transcription_task_response_instance = TranscriptionTaskResponse.from_json(json)
# print the JSON string representation of the object
print(TranscriptionTaskResponse.to_json())

# convert the object into a dict
transcription_task_response_dict = transcription_task_response_instance.to_dict()
# create an instance of TranscriptionTaskResponse from a dict
transcription_task_response_from_dict = TranscriptionTaskResponse.from_dict(transcription_task_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


