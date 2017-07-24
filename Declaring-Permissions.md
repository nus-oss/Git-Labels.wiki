Before using most of chrome's API, you must declare permissions needed in the extension's manifest like shown below:

```json
"permissions": [ "tabs",
                 "https://github.com/*", 
                 "http://github.com/*" ]
```
To learn more about permissions, visit <https://developer.chrome.com/extensions/declare_permissions>