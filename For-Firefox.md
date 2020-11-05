## Installation

### Manually Install from source

Add-ons > Debug Add-ons > Load Temporary Component > Choose manifest.json

### Install from File package (.xpi)

[Download .xpi](https://raw.githubusercontent.com/RintarouTW/LaTeX4TwitchChat/blob/master/web-ext-artifacts/latex_for_twitch_chat_extension-1.0-an%2Bfx.xpi)

Add-ons > Install From File > locate the .xpi file.

### Known Issues

**Two functions not working like Chrome**

- History (100% not working in Firefox)
- Auto send code to the chat after sent on the code editor.

**The same reason(root cause)**

Firefox doesn't support paste text to textarea by codes.
So the message history function(up/down key in the input box) won't work like Chrome.