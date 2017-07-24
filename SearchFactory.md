## Description
The **SearchFactory** is a UI component factory that constructs the search panel found with the extension's issue page sidebar. In order to quickly locate the desired label, users can search for labels by typing within the search input box. Once the user has found their desired label, they can select or deselect labels by pressing the space key. When the user has finished selecting or deselecting labels, users can press enter to apply the labels that they have selected.

## Preview of search panel
![](https://github.com/GitHubExtensions/Git-Labels/blob/master/readme-resources/images/search.png)

## Overview of SearchFactory
+ You can use the ```create()``` function to create a search panel element with event handlers attached.
+ The label name matching algorithm is more forgiving towards missing dots or dashes and thus **a-allocated** is matched even though the user enters **aallocated**. In addition, the user can search >>>>
+ Key down events emitted by the search input box when the user types within the search input box are handled by the ```handleKeyDownEvent()``` function.
+ Input change events emitted by the search input box when the input changes are handled by the ```handleInputChangeEvent()``` function.
+ The search drop list is populated with matched labels using the ```populateSearchList()``` function.
+ Click events emitted when a label item within the search drop list is clicked on by the user are handled by the ```handleListItemClickEvent()``` function
+ In order to show or hide the search drop list, you can call the ```showSearchList()``` or ```hideSearchlist()``` functions respectively.
+ Below is the HTML representation of the element that it creates:
```html
<div class="search-container ui raised segment">...</div>
```