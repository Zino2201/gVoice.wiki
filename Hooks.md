# Speech Recognition API

## GVoice.OnSpeechRecognized(text)
Called when speech is recognized

### Arguments
- text: The recognized text

### Example
```lua
hook.Add("GVoice.OnSpeechRecognized", "OnSpeechRecognizedHandler", function(text)
   print(text)
end)
```