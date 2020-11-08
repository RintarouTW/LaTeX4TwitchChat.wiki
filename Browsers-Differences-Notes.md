## Content Script

### import() 

import() in content script of Firefox doesn't work.

### Implicit Function Call

```
(function foo(){
})()
```
This is not supported in Firefox.

## Voice Speech

Chrome uses online service to implement the voice speech function, but Firefox uses local implementation.

synthesis.onchange would be differently triggered during initialization.

## execCommand()

copy/paste/inserText don't work on textarea/input of Firefox.

## Minors

### Version Number

Chrome doesn't support non-number version number (for ex: 1.0.3b is not allowed in manifest.json)

### CSS Layout & Color

div height may need to be specified in Firefox. or may be different font issue?
The color somehow looks a little bit different after hue-rotate(), may be different filter implementations.