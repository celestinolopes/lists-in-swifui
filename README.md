# Lists

A simple SwiftUI app that displays a list of people and their hobbies. Each list item shows the person's name, hobby, and an optional icon representing the hobby.

## Project Structure

- **ContentView.swift**: The main view that displays a list of people using `List` and `ForEach`. Each item in the list is rendered using the `RowItem` view.
- **RowItem.swift**: A reusable component that shows the person's name, hobby, and an optional hobby icon.
- **Person**: A data model (`struct`) representing a person with the following properties:
  - `id` – unique identifier (`UUID`)
  - `name` – person's name
  - `hobby` – person's hobby
  - `hobbyImage` – optional hobby icon (SF Symbol name)

## Features

- Displays a scrollable list of people.
- Clean, modern UI design:
  - Name in white with `headline` font.
  - Hobby in orange with `subheadline` font.
  - Hobby icon inside a red circle.
- Rounded corners and black background for each list item.
- Hides default row separators for a clean look (`.listRowSeparator(.hidden)`).

