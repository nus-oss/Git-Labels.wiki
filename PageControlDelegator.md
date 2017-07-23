## Description
The PageControlDelegator primarily decides which page controller should be called for a particular GitHub page by examining the value of the content attribute found on the meta tag element with name attribute of "analytics-location".

## All Analytics-locations currently used
```
/<user-name>/<repo-name>/issues/new
/<user-name>/<repo-name>/issues/show
/<user-name>/<repo-name>/labels/index
/<user-name>/<repo-name>/compare/show
/<user-name>/<repo-name>/pull_requests/show
```

## What does PageControlDelegator do?
It listens to the url change notification sent by the background page via chrome [message passing API](https://developer.chrome.com/extensions/runtime#method-sendMessage)


