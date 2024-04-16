![Typo Fixed With Corner Mask](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/d29f79aa-b53c-4362-9ffd-d4a1a99cb2a8)

# Getting Started 
Welcome! MaterialUIKit is a SwiftUI package that provides a set of user interface components inspired by Google's Material Design, this guide will help you quickly integrate MaterialUI components into your SwiftUI projects.

# Installation
To install MaterialUIKit in your Xcode project, you can use CocoaPods or Swift Package Manager.
                                            
<details>
<summary> <strong> CocoaPods </strong> </summary>
<br>
                                            
-  Add the following line to your Podfile:
                                            
```ruby
pod 'MaterialUIKit'
```
- Then run `pod install` to install the framework.
                                            
</details>

<details>
<summary> <strong> Swift Package Manager </strong>  </summary>
<br>

- In Xcode, go to `File -> Swift Packages -> Add Package Dependency` and enter the repository URL:

```other
https://github.com/aumChauhan/MaterialUIKit.git
```
> NOTE: Make sure to add the latest version of MaterialUIKit [v1.1.0](https://github.com/aumChauhan/MaterialUIKit/releases/tag/1.1.0).                                            
</details>

# Set Up
- To quickly setup your SwiftUI app with MaterialUI components, initializes `MaterialUIKit.tint` with your preferred color theme:

```swift
import SwiftUI
import MaterialUIKit

@main
struct YourApp: App {
    init() {
        // Set up MaterialUIKit with your preferred color theme
        MaterialUIKit.tint = MUIColorThemes.blue
    }

    var body: some Scene {
        WindowGroup {
            ContentView()
        }
    }
}
```
- The `tint` property in `MaterialUIKit` allows you to define the color theme for your app. By default, it is set to `MUIColorThemes.pink`. However, you can customize it by choosing other available themes from `MUIColorThemes` or you can create your own custom themes.

>**NOTE:**
>**For best results and consistent styling across the app, it's recommended to wrap all MaterialUIKit components inside the `MUIBlankView` or `MUINavigationView`.**

# Creating Custom Themes
- To create a custom theme, you can define your own color palette conforming to the `MUIColorThemeProtocol` protocol. Here's an example of creating a custom theme:

```swift
import MaterialUIKit

struct CustomColorTheme: MUIColorThemeProtocol {
    func accent() -> Color {
        return Color("CustomAccentColor")
    }
   
    func background() -> Color {
        return Color("CustomBackgroundColor")
    }
    
    func secondaryBackground() -> Color {
        return Color("CustomSecondaryBackgroundColor")
    }

    // Add more color properties as needed...
}

// Initialize MaterialUI with your custom color theme
MaterialUIKit.tint = CustomColorTheme()

```

# Color Palette Access

- MaterialUIKit offers a set of predefined color palettes to style your SwiftUI components consistently. 

- To access MaterialUIKit color palettes, we've added an extension to the `Color` type & `ShapeStyles` protocol. This allows you to use predefined colors directly in your SwiftUI views.

**Accent Colors**
- `.muiAccent`: Returns the accent color from the MaterialUIKit color palette.

**Tonal Colors**
- `.muiTonal`: Returns the tonal color suitable for various UI elements.

**Background Colors**
- `.muiBackground`: Returns the primary background color.
- `.muiSecondaryBackground`: Returns the secondary background color.
- `.muiTertiaryBackground`: Returns the tertiary background color.

**Title Colors**
- `.muiAccentTitle`: Returns the accent title color.
- `.muiPrimaryTitle`: Returns the primary title color.
- `.muiSecondaryTitle`: Returns the secondary title color.

```swift

Text("Hello")
  .foregroundStyle(.muiPrimaryTitle)
```

>_Now you're all set to use MaterialUIKit components in your app's UI. Explore the available components and their usage in the MaterialUIKit documentation._

