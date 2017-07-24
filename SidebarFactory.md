## Description
**SidebarFactory** is the UI component factory that constructs the side bar container containing the header, selected labels container, search panel and group label containers manufactured by their corresponding UI component factories.

## Preview of the empty sidebar that it creates
![](https://github.com/GitHubExtensions/Git-Labels/blob/master/readme-resources/images/wiki-empty-sidebar-preview.png)

## Events subscribed
+ ```search-bar/apply-selected-labels``` - reacts by hiding the sidebar
+ ```search-bar/escape-key-triggered``` - reacts by hiding the sidebar

## Overview of SidebarFactory
+ You can create a sidebar element using the ```create()``` function.
+ Initialize the sidebar state using the ```initializeSideBarState()``` function. If the sidebar has not been initialized, it will not work.
+ Below is the HTML representation of the element that it creates:
```html
<div class="git-flash-labels-sidebar ui right vertical inverted labeled wide sidebar menu">...</div>
```