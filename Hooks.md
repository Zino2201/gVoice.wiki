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

## GVoice.LogImpl(msg, r, g, b, a)
Called when GVoice log
### Arguments
- r: R color channel
- g: G color channel
- b: B color channel
- a: A color channel
- text: The recognized text

### Example
```lua
hook.Add("GVoice.LogImpl", "GVoiceLogImplHandler", function(msg, r, g, b, a)
    MsgC(Color(r, g, b, a), "[GVoice] ".. msg.."\n")
end)
```