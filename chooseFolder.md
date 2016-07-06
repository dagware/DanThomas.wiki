
```js
(function() {
	'use strict';
	ObjC.import('AppKit');

	var app = Application.currentApplication();
	app.includeStandardAdditions = true;

	var folder;
	try {
		folder = app.chooseFolder({withPrompt: "Select a Folder"}).toString();
	} catch (e) {
		folder = "";
	}

	return folder;

})();
```