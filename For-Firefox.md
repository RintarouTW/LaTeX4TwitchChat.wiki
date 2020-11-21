## Installation

### Manually Install from source

Add-ons > Debug Add-ons > Load Temporary Component > Choose manifest.json

### Install from File package (.xpi)

[Download .xpi](https://raw.githubusercontent.com/RintarouTW/LaTeX4TwitchChat/master/web-ext-artifacts/latex_for_twitch_chat_extension-1.1.1-an%2Bfx.xpi)

Add-ons > Install From File > locate the .xpi file.

### Known Issues

**Two functions are not working like Chrome**

- History (100% not working in Firefox)
- Auto send code to the chat after sent on the code editor.

**The same reason(root cause)**

Firefox doesn't support paste text to textarea by codes.
So the message history function(up/down key in the input box) won't work like Chrome.
But after u sent the code, the '!pre #hash' string is copied to the clipboard, u can still paste them into the input box manually via <kbd>ctrl/cmd</kbd> + <kbd>v</kbd>