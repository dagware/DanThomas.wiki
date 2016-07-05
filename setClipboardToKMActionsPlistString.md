
```js
ObjC.import('AppKit');

// Sets the clipboard to the KM Actions Plist string, so it can be pasted
// into the KM editor as one or more actions.
function setClipboardToKMActionsPlistString(str) {
	setClipboardStringForType(str, kmConstants.actionsClipboardType);
}
```

Uses:
* [setClipboardStringForType](setClipboardStringForType)
* [getClipboardTypes](getClipboardTypes)

## For a complete example, see:
* [DEMO - Clipboard Read, Write, and KM Action/Macro Plist example](DEMO - Clipboard Read, Write, and KM Action Macro Plist example)