# Overview
- The `MUICardView` SwiftUI component represents a MaterialUI style card.

# Usage
- To use `MUICardView`, you can create an instance by providing the necessary parameters. There are two initializers available for creating cards with automatic or specified layouts and styles.

# Parameters
- `heading`: The heading text of the card.
- `subheading`: The subheading text of the card.
- `image`: The image name for the card.
- `cardType`: The type of card layout.
- `cardStyle`: The style of the card.
- `content`: The content view of the card.

# MUICardType

An enumeration to specify the type of card layout.

- `.automatic`: Automatically determines the card layout based on content.
- `.horizontal`: Horizontal card layout.
- `.stack`: Stack card layout.

# MUICardStyle

An enumeration to specify the style of the card.

- `.elevated`: Elevated card style.
- `.tonal`: Tonal card style.

# Example
- Default Card: The card type is set to `.automatic`, and the card style is set to .tonal.

```swift
MUICardView(
    heading: "Automatic Card",
    subheading: "Subtitle",
    image: "cardImage",
    content: {
        Text("Content goes here.")
    }
)
```

- Custom Card: The card type is set to `.horizontal`, and the card style is set to `.elevated`. Additional content, such as a Text view, can be added.

```swift
MUICardView(
    heading: "Custom Card",
    subheading: "Subtitle",
    image: "cardImage",
    cardType: .horizontal,
    cardStyle: .elevated,
    content: {
        Text("Content goes here.")
    }
)
```

# Preview
![Card](https://github.com/aumChauhan/MaterialUIKit/assets/83302656/26f95772-1fd1-4d6f-9cd4-1ea49b79a4fb)
