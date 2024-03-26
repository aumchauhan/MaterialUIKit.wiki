# Overview
- `MUINavigationView` is a custom navigation view that provides a MaterialUI-styled navigation bar.

# Usage
## Creating a Basic Navigation View

```swift
MUINavigationView {
    // Your content goes here
    Text("Hello, World!")
}
```

- You can customize the appearance of the navigation bar using modifiers provided by the `MUINavigationView`.

## Navigation Title
- `muiNavigationTitle(_ title: String)`: Sets the title of the navigation bar.

```swift
MUINavigationView {
    // Your content goes here
    Text("Hello, World!")

    .muiNavigationTitle("My Title")

}
```

## Header Style
- `muiNavigationHeaderStyle(_ style: MUINavigationHeaderStyle)`: Sets the style of the navigation bar header.

```swift
MUINavigationView {
    // Your content goes here
    Text("Hello, World!")

    .muiNavigationTitle("My Title")

    .muiNavigationHeaderStyle(.large) 
}
```

## Toolbar 
- `muiToolbar(content: @escaping () -> Content)`: Defines the content for the toolbar.

```swift
MUINavigationView {
    // Your content goes here
    Text("Hello, World!")

    .muiNavigationTitle("My Title")

    .muiToolbar {
        // Your toolbar content goes here
        Button("Action") {
            // Handle the action
        }
    }
 }

```

- `muiNavigationBarBackButtonHidden(_ hidden: Bool)`: Hides or shows the back button on the navigation bar.
```swift
MUINavigationView {
    // Your content goes here
    Text("Hello, World!")

    .muiNavigationTitle("My Title")

    .muiToolbar {
        // Your toolbar content goes here
        Button("Action") {
            // Handle the action
        }
    }

    .muiNavigationBarBackButtonHidden(false)
 }
```

# MUINavigationLink
- `MUINavigationLink` is a navigation link that automatically embeds the destination view in a `MUINavigationView`.

```swift
MUINavigationLink(destination: {
    // Your destination content goes here
    Text("Destination View")
}, label: {
    // Your label content goes here
    Text("Go to Destination")
})
```

# MUINavigationHeaderStyle
- `MUINavigationHeaderStyle` is an enumeration representing different styles for navigation bar headers.

- `.large`: A large-style navigation bar header.
- `.inline`: An inline-style navigation bar header.

# Preview
![Navigation View](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/ed4a980a-44ac-4b1d-93f6-b41bc429bbdb)
