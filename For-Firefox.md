## Installation

Add-ons > Debug Add-ons > Load Temporary Component > Choose manifest.json

### How to prevent installation after closed Firefox.

Firefox release version will remove the temporary loaded extensions after you closed Firefox application.

Install the developer edition of Firefox instead, it would reserve the temporary loaded extensions.

### Two functions not working like Chrome

- History (100% not working in Firefox)
- Auto send code to the chat after sent on the code editor.

The same reason(root cause):
Firefox doesn't support paste text to textarea by codes.

So the message history function(up/down key in the input box) won't work like Chrome.