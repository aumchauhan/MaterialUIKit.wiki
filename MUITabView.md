# Overview
- The `MUITabView` SwiftUI component combines main content with a MaterialUI-style tab bar for easy navigation.

# Usage

## Tab Item
- To set up a tab bar item with a specified system image, title, and selection binding, use the `muiTabBarItem()` modifier:

```swift
YourView()
    .muiTabBarItem(systemImage: "heart.fill", title: "Favorites", selection: $selection)
```

## Tab View
- Create a `MUITabBarView` by wrapping your main content with the tab bar:

# Example

```swift
MUITabBarView(selection: $selection) {
    YourContentView()
        .muiTabBarItem(systemImage: "house.fill", title: "Home", selection: $selection)

    AnotherView()
        .muiTabBarItem(systemImage: "heart.fill", title: "Favorites", selection: $selection)

    YetAnotherView()
        .muiTabBarItem(systemImage: "person.fill", title: "Profile", selection: $selection)
}
```

# Preview
![Tab Bar](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/ee88decc-1be5-41ee-89e6-16a809d4deed)
