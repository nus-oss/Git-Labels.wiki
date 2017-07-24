## Description
The LayoutManager organizes the various UI components constructed by their corresponding UI component factories which include [SelectedLabelsFactory](./SelectedLabelsFactory), [SearchFactory](./SearchFactory) and many more.

## Preview of UI components that LayoutManager manages
![](https://github.com/GitHubExtensions/Git-Labels/blob/master/readme-resources/images/wiki-launch-button.png)
![](https://github.com/GitHubExtensions/Git-Labels/blob/master/readme-resources/images/wiki-launch-button-expanded.png)
![](https://github.com/GitHubExtensions/Git-Labels/blob/master/readme-resources/images/wiki-sidebar-preview.png)

## UI component factories that it manages
+ [**LaunchButtonFactory**](./LaunchButtonFactory) - constructs launch button
+ [**SideBarFactory**](./SideBarFactory) - constructs sidebar container
+ [**LabelGroupsFactory**](./LabelGroupsFactory) - constructs the collapsible containers containing labels sorted into their groups
+ [**SelectedLabelsFactory**](./SelectedLabelsFactory) - constructs the container holding the selected labels
+ [**SearchFactory**](./SearchFactory) - constructs the search panel

## Overview of LayoutManager
+ When the user has just landed on an issue page, the ```initializeUI()``` method from the layout manager will be invoked by the appropriate issue page controllers to build a skeleton sidebar UI without any data. The rationale behind this decision is to enable users to be able to quickly interact with the sidebar UI before having all the data loaded since retrieving and loading data takes some time. The skeleton sidebar UI is constructed using the ```addUIComponentsToSideBar()``` function.
+ ```populateUIWithData(storage)``` is called after retrieving the required data in order to update the UI with data stored within the **ItemStorage** container passed in.
+ It also contains a ```cleanup()``` function that is called every time when the user lands on a Github page to hide the sidebar and launch button.